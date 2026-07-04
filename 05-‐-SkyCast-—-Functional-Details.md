# Skycast — Functional Details (v1)

Functional specification for Skycast, a web-based agentic weather app. The input is a natural-language question; the output is an agent-reasoned answer backed by glanceable forecast data. This document derives the functional behavior from the UX design captured in [skycast ux design](https://github.com/satsgun/Skycast/wiki/UX-Design).

Scope decisions for v1 are recorded inline; deferred capabilities are listed in the roadmap at the end.

---

## 1. Input handling

- Natural-language free-text input is the sole primary interaction — no forms, dropdowns, or structured query builders. The placeholder is context-adaptive: "Ask about the weather…" on first load, "Ask a follow-up…" after an answer, "Or type the full city name…" during clarification.
- Starter chips on the empty state are a fixed set that teaches the agent's capability range, including agentic prompts ("What should I wear today?"). Follow-up chips after each answer are generated from the current response rather than drawn from a fixed menu.
- The text input stays active even when chips or options are presented (clarification, errors), so typing is always available as an override path.

## 2. Query understanding — Stage 1: Decompose

The raw natural-language query is passed to the LLM, which produces a structured representation of *what weather information is required to answer it*. This data-needs spec is deliberately independent of any particular API, and captures:

- **Location(s)** named in the query, or a flag to use the default location when none is named.
- **Forecast granularity** implied by the question — current conditions, hourly, or daily.
- **Time window**, resolved from natural language to concrete bounds ("this evening" → today 17:00–21:00; "this weekend" → Saturday–Sunday).
- **Weather variables** the answer actually depends on — e.g. precipitation probability for an umbrella question; temperature, wind, and condition for a "what should I wear" question.
- **Response intent** — decision/judgment, multi-day outlook, or multi-location comparison.

The output of this stage is the contract the rest of the pipeline fulfills. The response format downstream follows the response intent.

## 3. Tool planning — Stage 2: Plan

The data-needs spec is translated into an ordered set of tool calls. Planning resolves two things: *which* tools are needed and *what order* they run in.

- **Ordering is driven by data dependencies, not a fixed script.** The only genuine dependency in this app is **geocode-before-forecast**: a named location must be resolved to coordinates before the forecast tool can run.
- **Independent calls run in parallel.** Forecasts for two different cities in a comparison are planned as parallel calls, not sequential ones.
- **Steps are skipped when not needed.** When the location is already coordinates or the default, the geocode step is omitted.

> Implementation note: Stages 1 and 2 are implemented as two separate LLM calls rather than fused into one. Separation costs latency and tokens but enables per-stage model routing, independent evaluation, and provider selection — see [ADR-0001](https://github.com/satsgun/Skycast/wiki/08-%E2%80%90-ADR%E2%80%900001:-Decompose-and-Plan-as-Separate-LLM-calls).

## 3a. Execution — Stage 3: Execute

- Planned calls run against the configured weather provider (Open-Meteo in v1, behind the provider agnostic seam  — see [ADR-0002](https://github.com/satsgun/Skycast/wiki/09-%E2%80%90-ADR%E2%80%900002:-Provider%E2%80%90Agnostic-Tool-Interface)), with the thinking-state UI streaming each step (understood → resolved locations → calling tool → summarize).
- Results are collected and passed back to the LLM for the answer-first synthesis in [§4](https://github.com/satsgun/Skycast/wiki/05-%E2%80%90-SkyCast-%E2%80%94-Functional-Details#4-response-composition).
- A geocoding result with **multiple matches** does not auto-pick: the stream emits a clarification event carrying the candidates (each with coordinates) and closes. Resolution happens in the front end [(§5)](https://github.com/satsgun/Skycast/wiki/05-%E2%80%90-SkyCast-%E2%80%94-Functional-Details#5-clarification--disambiguation). **Zero matches** triggers the location-not-found error [(§6)](https://github.com/satsgun/Skycast/wiki/05-%E2%80%90-SkyCast-%E2%80%94-Functional-Details#6-error-handling).

## 4. Response composition — Stage 4: Synthesize

- **Answer-first synthesis.** A one-to-two-sentence conclusion that directly answers the asked question, leading with the decision or the exception — not a neutral data recital.
- **Supporting forecast card** beneath the answer as auditable evidence: icon, temperature, feels-like, condition label, humidity, wind.
- **Hourly strip** (point-in-time / intraday queries): five cells with per-hour icon and temperature; the hour relevant to the question is visually highlighted.
- **Daily strip** (multi-day queries): five day-cards with icon and high/low; the relevant day highlighted.
- **Comparison layout** (multi-city queries): parallel forecasts summarized into a single compared conclusion.

## 5. Clarification & disambiguation

- **Ask before guessing.** On an ambiguous location (multiple geocoding matches), the agent asks rather than silently defaulting to the largest match.
- **One-tap resolution.** Each candidate is shown with [disambiguating](https://github.com/satsgun/Skycast/wiki/SkyCast-%E2%80%94-Sequence-Diagram#disambiguation) metadata (region, population) and [resolves](https://github.com/satsgun/Skycast/wiki/SkyCast-%E2%80%94-Sequence-Diagram#resolution) on a single tap that opens a fresh `/query` carrying the chosen coordinates and the original intent — the backend stays stateless, and no dedicated resolution endpoint exists; a typed override remains available.

## 6. Error handling

Two distinct failure classes, handled differently, with no dead ends:

- **User-correctable (location not found):** the agent admits the miss and offers fuzzy-matched suggestion chips.
- **System (provider unreachable):** the agent stays calm, surfaces data freshness ("last data from 8 minutes ago"), and offers **Retry** and **Show last cached**.
- **Severity encoding:** a neutral status pill for correctable errors; a danger-colored pill and border for system outages.

## 7. Settings (v1 subset)

- **Default location** — used when no city is named in the query.
- **Units** — temperature (°C/°F), wind speed (km/h / mph / m/s), time format (12h/24h). Persisted, and reformat all displayed data.
- *Excluded in v1:* current-location toggle, all notification settings.

## 8. Session

- **Conversation context persists for 30 minutes.** Follow-ups carry location and time context forward within the window.
- After 30 minutes of inactivity, the session resets to the empty/first-load state.

## 9. State inventory (v1)

The app implements these distinct UI states: empty/first-load, thinking/tool-calling, primary answer, multi-day answer, comparison answer, location clarification, location-not-found error, service-offline error, and settings.

---

## Deferred to later versions (roadmap)

- [Roadmap](https://github.com/satsgun/Skycast/wiki/Skycast-%E2%80%94-Roadmap-(post%E2%80%90v1)) — Capabilities deferred beyond v1

---

## Related artifacts

- [SkyCast UX Design](https://github.com/satsgun/Skycast/wiki/UX-Design) — the UX principles this functional spec derives from, with mockups.