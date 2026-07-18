# ADR-0006: Relative Time Is Resolved After Geocoding
 
- **Status:** Accepted
- **Date:** 2026-07-19
- **Deciders:** Skycast architecture
- **Related:** ADR-0001 (decompose/plan separate calls), ADR-0002 (provider interface), `task-14-stage1-decompose.md`, `task-15-stage2-plan.md`, `task-16-stage3-execute.md`, `task-21-defer-time-resolution.md` (implementation)
---
 
## Context
 
Queries routinely contain **relative time expressions** — "this evening", "2 PM", "tomorrow", "over the weekend". To fetch a forecast, these must become a concrete `TimeWindow` (tz-aware start/end bounds). Resolving them correctly requires a **timezone**, because "this evening" is a different absolute interval in Tokyo than in Los Angeles.
 
The pipeline order is decompose → plan → execute, and **geocoding happens in execute** — geocoding is what returns a location's timezone (`Location.timezone`). Decompose, the first stage, is where a natural-language query is turned into structured intent. The question this ADR settles: **at which stage is a relative time expression resolved into concrete bounds?**
 
The tension is an ordering one. Decompose is the natural place to *understand* time intent (it's the language-understanding stage), but it runs before the pipeline knows the timezone of a location that was merely *named* in the query and not yet geocoded.
 
### Forces
- For the **default** or **carried** location, the timezone is already known — those arrive as resolved `Location`s (with `timezone`) via session context. No ordering problem.
- For a **freshly-named** location ("weather in Tokyo this evening"), decompose has no structurally-supplied timezone. The only way for decompose to concretize the window is to rely on the **LLM's general knowledge** of the city's UTC offset.
- Relying on model general knowledge works for well-known cities but is **not a hard guarantee**: it degrades for obscure locations and near daylight-saving-time boundaries, and it makes a correctness property depend on model recall rather than on data.
- The resolving timezone is a **property of the location**, and the location's timezone is a **product of geocoding**. Resolving time before geocoding is resolving it before the necessary input exists.
### Options considered
- **A — Resolve in decompose (status quo before this ADR).** Decompose emits concrete `TimeWindow` bounds. For named-but-not-yet-geocoded locations, it uses the model's general knowledge of the timezone. Simple, but bases a correctness property on model recall; wrong for obscure places and DST edges.
- **B — Resolve after geocoding.** Decompose emits a *relative-time descriptor* (structured intent); a deterministic resolver computes the concrete `TimeWindow` once geocoding has supplied the location's timezone. The user's own timezone (`QueryRequest.now`) remains the fallback where no location-specific timezone applies.
## Decision
 
**Adopt Option B: relative time is carried as a structured descriptor out of decompose and resolved into a concrete `TimeWindow` after geocoding**, using the resolved location's timezone (falling back to the user's timezone when no location-specific one applies).
 
Decompose outputs a `RelativeTimeSpec` rather than absolute bounds for a named location it has not geocoded. A pure, deterministic resolver turns that descriptor into tz-aware bounds at the first point in the pipeline where the timezone is guaranteed available — after the geocode phase, before the forecast call. The `TimeWindow` and `ForecastRequest` shapes are unchanged; only **when** the window is computed moves.
 
## Rationale
 
- **Resolve where the input exists.** The resolving timezone belongs to the location, and the location's timezone is produced by geocoding. Computing the window after geocoding puts the resolution at the first point where its necessary input is guaranteed present, rather than guessing the input a stage early.
- **Correctness by construction, not by recall.** Option A makes "did we pick the right evening?" depend on whether the model happened to know a city's offset. Option B makes it a deterministic function of the geocoded timezone — testable, DST-aware, and correct for obscure locations the model may not know.
- **Consistent with separate-stage design (ADR-0001).** Stages already have distinct responsibilities; letting decompose own *time intent* while a downstream deterministic step owns *time concretization* is the same "understanding vs. mechanism" split that separates decompose (LLM) from plan (deterministic).
- **No new model call.** The resolver is pure code. The change removes a fragile dependency on model knowledge without adding LLM cost.
- **Fallback preserved.** Where no location-specific timezone applies (e.g. current conditions for a carried location), the user's `now` timezone remains the sensible default — the decision narrows, not removes, timezone sourcing.
## Consequences
 
- `DataNeedsSpec` carries a `RelativeTimeSpec` (time intent) instead of a concrete `TimeWindow` for named locations; the decompose tool schema, prompt contract, and fixtures reflect this.
- A new deterministic `resolve_window(descriptor, timezone, now)` function is the sole place relative-time-to-bounds logic (including DST handling) lives and is tested.
- Execute resolves each chain's window from its geocoded `Location.timezone` before the forecast phase; skip-geocode chains (default/carried/resolved coordinates) resolve immediately, since their timezone is already known.
- Plan must reason about forecast **horizon** (for the `max_forecast_days` capability check) from the descriptor where the window isn't yet concrete — without full concretization.
- This is a cross-cutting change to committed Tasks 14, 15, and 16, scoped in `task-21-defer-time-resolution.md`. It is a field swap plus a resolver plus one wiring point — not a pipeline redesign.
- The window's absolute bounds now correctly reflect the *queried location's* local time, fixing the class of bug where a user in one timezone asks about weather in another and receives the wrong interval.
 
