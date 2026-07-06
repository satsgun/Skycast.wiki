# SkyCast — Backend Build Tasks (v1)
 
Dependency-ordered task list for the SkyCast FastAPI backend. Ordering is bottom-up: shared types and the provider layer come first so the pipeline stages and the orchestrator can be built and tested against them. Building in this order lets the whole pipeline be exercised offline against `InMemoryProvider` before `OpenMeteoProvider` exists — the ADR-0002 payoff and the basis of the evaluation harness.
 
Companion to [skycast functional details](https://github.com/satsgun/Skycast/wiki/05-%E2%80%90-SkyCast-%E2%80%94-Functional-Details), the ADR set (0001–0005), and the [architecture](https://github.com/satsgun/Skycast/wiki/Skycast-%E2%80%94-System-Architecture) and [sequence](https://github.com/satsgun/Skycast/wiki/SkyCast-%E2%80%94-Sequence-Diagram) diagrams.
 
---
 
## Phase 1 — Foundation: provider-agnostic types
 
These are the canonical schema the agent and UI reason over. Nothing above the provider seam sees provider-specific shapes (ADR-0002).
 
- [ ] **Condition-code enum.** A provider-agnostic enum representing weather conditions (e.g. `CLEAR`, `PARTLY_CLOUDY`, `CLOUDY`, `RAIN`, `SNOW`, `STORM`, `FOG`, …). Drives icon selection in the UI; every provider maps its own codes into this.
- [ ] **`Location` type.** Provider-neutral geocoding result: name, region/admin area, country, coordinates (lat/long), population. Feeds both the clarification candidates and the forecast call.
- [ ] **`Forecast` / `WeatherReading` normalized object.** Provider-agnostic forecast: a series of time-stamped readings (`timestamp`, `temperature`, `feels_like`, `precip_probability`, `wind_speed`, `condition_code`) plus units metadata and the resolved `Location`. This is what every provider returns and what stages 3–4 consume.
## Phase 2 — Provider seam
 
- [ ] **Task 4 — `WeatherProvider` interface + supporting types.** The ABC contract (`geocode`, `fetch_forecast`, `capabilities`) plus the coupled value types it references: `Granularity`, `WeatherVariable`, `TimeWindow`, `ForecastRequest`, `ProviderCapabilities`, and a provider-neutral `ProviderError`. Bundled into one task because they are meaningless apart from the interface (ADR-0002).
- [ ] **Task 5 — `InMemoryProvider`.** Implements `WeatherProvider` with fixed, mocked `Location` and `Forecast` data. Enables offline, deterministic testing of the entire pipeline with zero network — the substrate for the evaluation harness. Simulates the branch cases: single match, zero matches, multiple matches (clarification), and provider failure.
## Phase 3 — FE↔BE contract
 
- [ ] **SSE event schema.** Define the event types and payload shape for each, as the explicit FE↔BE contract (ADR-0003):
  - `step` — a thinking-state progress line (payload: human-readable label + optional stage id).
  - `clarify` — terminal: ambiguous location; payload is the candidate `Location[]` (each with coordinates).
  - `answer` — terminal: payload is the answer-first text + structured card data.
  - `error` — terminal: payload is an error kind (e.g. `not_found`, `provider_unreachable`) + display message.
## Phase 4 — Pipeline stages
 
Build stages 1, 2, 4 first (they are self-contained transforms); stage 3 last, as it is the most complex and depends on the provider layer above.
 
- [ ] **Stage 1 — `decompose(query, session_ctx) -> DataNeedsSpec`.** Turns the natural-language query plus session context into the provider-neutral data-needs spec: location (or default flag), granularity, time-window, `vars=[precip_probability, wind, temp, condition_code, …]`, and intent. The spec is the artifact carried through the rest of the pipeline (intent is read from it again at stage 4).
- [ ] **Stage 1 LLM prompt.**
- [ ] **Stage 2 — `plan(data_needs_spec) -> ToolPlan`.** Turns the spec into an ordered tool chain with dependencies noted. The one real dependency is geocode → forecast; independent calls (e.g. multi-city comparison) are marked parallel. Skips geocode when coordinates are already present. Implemented as a separate LLM call from stage 1 (ADR-0001).
- [ ] **Stage 2 LLM prompt.**
- [ ] **Stage 4 — `synthesize(forecast, intent) -> AnswerPayload`.** Turns the normalized forecast plus the intent (from the stage-1 spec) into an answer-first response — leading with the decision/exception — plus the structured card data for the UI.
- [ ] **Stage 4 LLM prompt.**
- [ ] **Stage 3 — `execute(tool_plan) -> Forecast | Clarify | Error`.** Runs the planned tool chain against the active provider, honoring dependencies. This is the most branch-heavy stage; break it into:
  - [ ] Run the plan in dependency order (geocode before forecast; parallelize independent calls).
  - [ ] **Geocode outcome handling:** 1 match → proceed to forecast; 0 matches → `not_found`; >1 match → emit `clarify` (candidates with coords) and stop.
  - [ ] **Forecast outcome handling:** success → return normalized `Forecast`; provider unreachable → `provider_unreachable` error (frontend shows browser-cached fallback).
  - [ ] Emit a `step` event as each stage begins (wired via the orchestrator).
> Note: stage 3 has no LLM prompt — it is execution, not an LLM call. Only stages 1, 2, and 4 call the LLM.
 
## Phase 5 — Orchestrator (the spine)
 
- [ ] **Pipeline orchestrator / generator.** Drives decompose → plan → execute → synthesize in sequence and **yields SSE events between stages** rather than returning a single value (the generator structure required by ADR-0003). Maps each stage transition to a `step` event, and terminal outcomes to `clarify` / `answer` / `error`. This is what connects the four stage functions to the SSE schema.
- [ ] **`/query` SSE endpoint (FastAPI).** Wraps the orchestrator generator as an SSE response; accepts `{ query, session context (incl. settings, resolved coords) }`. The single backend endpoint — no REST (ADR-0003).
- [ ] **Cross-cutting:** CORS (Vercel↔Render), input validation, and error mapping from internal outcomes to `error` events.
## Phase 6 — Real provider
 
- [ ] **`OpenMeteoProvider`.** The v1 `WeatherProvider` implementation. Confines all Open-Meteo specifics: geocoding + forecast base URLs, canonical-var → Open-Meteo parameter mapping, WMO weather-code → condition-enum mapping, unit handling, CC-BY 4.0 attribution, the `{"error": true, "reason": …}` error shape, and the multi-coordinate batching optimization (collapse parallel forecasts into one request, invisibly above the seam).
---
 
## Build-order rationale
 
Types and fakes first means stage 3, the orchestrator, and the SSE endpoint can all be tested against `InMemoryProvider` before any network code exists. `OpenMeteoProvider` is deliberately last: by the time it's built, the entire pipeline is already proven against deterministic data, so the only new risk it introduces is the Open-Meteo mapping itself — isolated behind the seam.
 
## Explicitly out of scope for v1 (see roadmap)
 
Model routing, multi-provider failover/selection/collation, and the e2b code-gen fallback. The interfaces above (`capabilities()`, the provider seam, separate stage calls) are shaped to make these additive later.
 
