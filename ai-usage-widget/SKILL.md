---
name: ai-usage-widget
description: Add a floating "AI usage and cost" widget (lightning-bolt button that opens a popover timeline of every LLM request with duration, token counts, estimated cost and pricing note) to any web project that calls an LLM API. Use when the user asks for a token utilization / token usage / AI cost widget, an LLM request timeline, or per-request cost tracking in a web UI.
---

# AI usage widget

Reproduces the widget from `football-analyzer`: a fixed round button (bottom-left) that opens a native `popover` card. Each LLM request becomes a timeline entry: `#NN · label`, a live timer while running, then total tokens, estimated cost, input/cached/output/reasoning tokens, and a footer with the per-1M-token pricing.

Two halves: **backend** computes usage + cost from the provider's `usage` object and returns it with every AI response; **frontend** wraps every AI fetch so each call is shown in the timeline.

## Step 0: Adapt to the project (do this first)

Read the project before writing anything. Find:

1. **Where the server calls the LLM** (every call site, not only the main one).
2. **Which provider/response shape** is used and map its usage fields:

   | Provider | input | cached input | output | reasoning |
   |---|---|---|---|---|
   | OpenAI Responses | `usage.input_tokens` | `usage.input_tokens_details.cached_tokens` | `usage.output_tokens` | `usage.output_tokens_details.reasoning_tokens` |
   | OpenAI Chat Completions | `usage.prompt_tokens` | `usage.prompt_tokens_details.cached_tokens` | `usage.completion_tokens` | `usage.completion_tokens_details.reasoning_tokens` |
   | Anthropic Messages | `usage.input_tokens` (uncached only) | `usage.cache_read_input_tokens` | `usage.output_tokens` | none (thinking is in output) |

   Anthropic note: `input_tokens` excludes cache reads/writes, so total input = `input_tokens + cache_read_input_tokens + cache_creation_input_tokens`; do not subtract cached from it.
3. **Current prices** for the model in use (per 1M tokens: input, cached input, output; plus any long-context tier and its threshold). Look them up or ask the user; never invent numbers. Make them overridable via env vars.
4. **Frontend style**: plain HTML/JS, React, etc. Reuse the project's CSS variables/colors where they exist; the CSS below is the dark-theme original.
5. **Server style** (Python stdlib, Express, FastAPI, ...) and how it keeps per-session state. If there is no session concept, use a module-level list (single user) or key by a session/conversation id.

Port the snippets to the project's language and conventions. They are reference implementations, not paste-only.

## Step 1: Backend

### 1a. Pricing config (env-overridable)

```python
LONG_CONTEXT_THRESHOLD = 272000          # input tokens; delete if the model has no long tier

def price_env(name, default):
    return float(os.environ.get(name, default))

PRICING = {
    "standard": {"input": price_env("PRICE_INPUT_PER_M", 8.0),
                 "cached": price_env("PRICE_CACHED_PER_M", 0.4),
                 "output": price_env("PRICE_OUTPUT_PER_M", 40.0)},
    "long":     {"input": price_env("PRICE_LONG_INPUT_PER_M", 16.0),
                 "cached": price_env("PRICE_LONG_CACHED_PER_M", 0.8),
                 "output": price_env("PRICE_LONG_OUTPUT_PER_M", 60.0)},
}
```

The values above are the football-analyzer's example rates. Replace them with the real rates of the project's model, and document the env vars in `.env.example`/README.

### 1b. Per-call usage record

Call once per LLM response, right after it arrives.

```python
def compute_usage(resp, label):
    u = resp.get("usage") or {}
    input_tokens = u.get("input_tokens", 0)
    cached = (u.get("input_tokens_details") or {}).get("cached_tokens", 0)
    output_tokens = u.get("output_tokens", 0)
    reasoning = (u.get("output_tokens_details") or {}).get("reasoning_tokens", 0)
    tier = "long" if input_tokens > LONG_CONTEXT_THRESHOLD else "standard"
    p = PRICING[tier]
    input_cost = (input_tokens - cached) * p["input"] / 1e6
    cached_cost = cached * p["cached"] / 1e6
    output_cost = output_tokens * p["output"] / 1e6      # reasoning is billed as output
    return {
        "label": label, "tier": tier,
        "input_tokens": input_tokens, "cached_tokens": cached,
        "output_tokens": output_tokens, "reasoning_tokens": reasoning,
        "total_tokens": u.get("total_tokens", input_tokens + output_tokens),
        "video_reads": 0,        # optional extra metric (tool calls). Rename or drop.
        "input_cost": input_cost, "cached_cost": cached_cost,
        "output_cost": output_cost, "cost": input_cost + cached_cost + output_cost,
    }
```

### 1c. Session summary

Keep `session["usage"] = []`, append `compute_usage(...)` under the session lock after every LLM call, then:

```python
def usage_summary(s):
    calls = s["usage"]
    keys = ["input_tokens", "cached_tokens", "output_tokens", "reasoning_tokens",
            "total_tokens", "video_reads", "input_cost", "cached_cost", "output_cost", "cost"]
    totals = {k: sum(c[k] for c in calls) for k in keys}
    return {"calls": calls, "totals": totals, "pricing": PRICING, "model": MODEL}
```

### 1d. Return it with every AI endpoint

Every endpoint that triggers an LLM call includes `"usage": usage_summary(session)` in its JSON. Optionally add `GET /api/usage/<session id>` that returns the same object.

Contract the frontend relies on: `usage.calls` (array, the **last** element is the call that just finished), `usage.pricing.{standard,long}.{input,cached,output}`, `usage.model`.

## Step 2: Frontend

### 2a. Markup

Place inside `<header>` (or anywhere in `<body>`; it is `position: fixed`):

```html
<button id="bolt" popovertarget="usageCard" aria-label="AI usage and cost" title="AI usage and cost">
  <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true"><path d="M14 2 4 14h7l-1 8 10-12h-7z" stroke="currentColor" stroke-linejoin="round" stroke-width="1.6"/></svg>
</button>
<div id="usageCard" popover>
  <h2>AI timeline <span id="turnCount">00</span></h2>
  <ol id="usageTable" reversed></ol>
  <div id="pricingNote"></div>
</div>
```

If the project defines `.card`/global `h2` styles, scope them (the ids below override them) or drop the `card` class.

### 2b. CSS

Assumes variables `--line`, `--mut`, `--fg`, `--acc`, `--away` (red). Define them if the project lacks them (`--line:#2a3441; --mut:#8b98a8; --fg:#e6edf3; --acc:#3ddc84; --away:#ff7b72`).

```css
#bolt{position:fixed;left:20px;bottom:20px;z-index:100;display:grid;place-items:center;padding:0;width:36px;height:36px;background:#10231f;border:1px solid #326450;border-radius:8px;color:#56efac;cursor:pointer;box-shadow:0 4px 16px #0006}
header:has(:popover-open) #bolt,#bolt:hover{border-color:var(--acc);background:#17372d}
#usageCard{inset:auto auto 64px 20px;margin:0;padding:0;width:min(342px,100vw - 24px);max-height:min(65dvh,100dvh - 84px);background:#10171e;border:1px solid #33444e;border-radius:8px;color:var(--fg);box-shadow:0 12px 36px #0008;font:12px/1.45 ui-monospace,Menlo,monospace}
#usageCard h2{position:sticky;top:0;z-index:1;margin:0;padding:9px 12px;background:#17212b;border-bottom:1px solid var(--line);font:600 11px ui-monospace,Menlo,monospace;letter-spacing:.08em;text-transform:uppercase;color:#bdd0df}
#turnCount{float:right;color:#56efac}
#usageTable{margin:0;padding:0 12px 0 18px;list-style:none}
#usageTable:empty:after{content:"No AI requests yet";display:block;padding:14px 0;color:var(--mut)}
.turn{position:relative;padding:10px 0 10px 15px;border-left:1px solid #355363;overflow-wrap:anywhere}
.turn:before{content:"";position:absolute;left:-4px;top:15px;width:7px;height:7px;background:#56efac;border-radius:50%;box-shadow:0 0 0 3px #10171e}
.turn.running:before{background:#63b7ff;box-shadow:0 0 8px #449eff}
.turn.failed:before{background:var(--away)}
.turn div{display:flex;justify-content:space-between;gap:6px;flex-wrap:wrap}
.turn time{color:#9cb1c4}
.turn p{margin:4px 0;color:#c2d3e2}
.turn small{display:block;color:#9cb1c4;font-size:11px}
.turn.running small{color:#63b7ff}
.okc{color:var(--acc)}
#pricingNote:not(:empty){padding:9px 12px;border-top:1px solid var(--line);color:var(--mut);font-size:10px}
@media(max-width:900px){#bolt{left:12px;bottom:12px}#usageCard{left:12px;bottom:62px}}
```

### 2c. JS

`esc` = the project's HTML-escape helper (add one if missing; user text goes into `innerHTML`). `post(path, body)` = the project's JSON POST helper that throws on error.

```js
const fmt = n => Number(n).toLocaleString("en-US");
const usd = n => "$" + Number(n).toFixed(n < 1 ? 4 : 2);
const $ = id => document.getElementById(id);

function newTimeline() { return { count: 0, seen: new Set() }; }
let timing = newTimeline();               // replace with a fresh one when the session resets (new upload, new chat...)

function duration(ms) {
  return ms < 60000 ? (ms / 1000).toFixed(1) + "s"
    : Math.floor(ms / 60000) + ":" + String(Math.floor(ms / 1000) % 60).padStart(2, "0");
}

// Wrap EVERY AI call with this instead of calling post() directly.
async function api(path, body) {
  const session = timing, start = performance.now();
  const labels = { "/api/chat": "Chat", "/api/analyze": "Analysis" };   // path -> label; adapt
  const turn = document.createElement("li");
  turn.className = "turn running";
  const number = String(++session.count).padStart(2, "0");
  $("turnCount").textContent = number;
  turn.innerHTML = `<div><strong>#${number} · ${esc(labels[path] || path)}</strong><time></time></div>
    ${body.message ? `<p>${esc(body.message)}</p>` : ""}<small role="status">Working…</small>`;
  $("usageTable").prepend(turn);
  const card = $("usageCard");
  if (!card.matches(":popover-open")) card.showPopover();   // auto-open when a request starts
  card.scrollTop = 0;
  const tick = () => turn.querySelector("time").textContent = duration(performance.now() - start);
  tick();
  const timer = setInterval(tick, 250);
  try {
    const data = await post(path, body);
    if (session === timing) renderUsage(turn, data.usage);
    return data;
  } catch (error) {
    turn.classList.add("failed");
    turn.querySelector("small").textContent = "Failed · " + error.message;
    throw error;
  } finally {
    clearInterval(timer); tick();
    turn.classList.remove("running");
  }
}

function renderUsage(turn, u) {
  const count = u?.calls?.length;
  const status = turn.querySelector("small");
  if (!count) { status.textContent = "Usage unavailable"; return; }
  if (timing.seen.has(count)) { status.textContent = "Cached result · No new usage"; return; }  // server returned a cached answer, no new call
  timing.seen.add(count);
  const c = u.calls[count - 1], p = u.pricing;
  status.remove();
  turn.insertAdjacentHTML("beforeend", `
    <div><b>${fmt(c.total_tokens)} tokens</b><b class="okc">${usd(c.cost)} est.</b></div>
    <small>Input ${fmt(c.input_tokens)} · Cached ${fmt(c.cached_tokens)}</small>
    <small>Output ${fmt(c.output_tokens)} · Reasoning ${fmt(c.reasoning_tokens)}</small>
    ${c.tier === "long" ? "<small>Long context</small>" : ""}`);
  $("pricingNote").textContent =
    `${u.model} · per 1M tokens: input $${p.standard.input}, cached $${p.standard.cached}, output $${p.standard.output} (reasoning tokens billed as output). ` +
    `Above ${LONG_CONTEXT_THRESHOLD_LABEL} input tokens: $${p.long.input} / $${p.long.cached} / $${p.long.output} for the whole request. Estimate only.`;
}

// On session reset (new upload / new conversation):
function resetUsage() {
  timing = newTimeline();
  $("usageTable").replaceChildren();
  $("turnCount").textContent = "00";
  $("pricingNote").textContent = "";
}
```

Notes:
- `timing.seen` guards against the server re-sending an old `usage` (cached endpoints): if the call count did not grow, no new call happened.
- The `session === timing` check drops results that arrive after a reset.
- If the model has no long-context tier, remove the `Above ... tokens` sentence and `tier` logic on both sides. Otherwise replace `LONG_CONTEXT_THRESHOLD_LABEL` with e.g. `"272K"` (or send the threshold from the server).
- Add or remove detail lines (extra metric such as video reads, tool calls, images) to match what the project's calls actually do.

## Step 3: Wire up and verify

1. Replace every direct frontend AI call (`post`/`fetch` to an LLM endpoint) with `api(path, body)` and add its label to `labels`.
2. Make sure every backend endpoint that calls the LLM appends `compute_usage(...)` and returns `usage`.
3. Call `resetUsage()` wherever the session restarts.
4. Add the price env vars to `.env.example` and a short "Pricing" note to the README.
5. Run the app, trigger one AI request, and check: the popover opens, the timer ticks, then the entry shows tokens and cost, and the footer shows rates. Trigger a failing request (bad key) and confirm the red failed entry. Check the layout at narrow width.
6. Check the numbers: `cost` for a call equals `(input - cached) * in_rate + cached * cached_rate + output * out_rate`, all per 1M.

## Gotchas

- Costs are estimates from published rates. Say so in the UI (the footer already does).
- Streaming responses: usage arrives in the final event (OpenAI needs `stream_options: {include_usage: true}` for Chat Completions; Anthropic sends it in `message_delta`). Compute after the stream ends.
- Multi-step server loops (tool use, retries) produce several provider calls per user action. Append a usage record for each, or sum them into one record, and keep "the last element is the newest" true.
- Never expose the API key to the frontend; only usage numbers go to the browser.
