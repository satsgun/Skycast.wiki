# ADR-0002: Provider-Agnostic Tool Interface

- **Status:** Accepted
- **Date:** 2026-06-28
- **Deciders:** Skycast architecture
- **Related:** [skycast implementation notes](https://github.com/satsgun/Skycast/wiki/06-%E2%80%90-SkyCast-%E2%80%94-Implementation-Notes#part-1--provider-agnostic-tool-architecture), skycast functional details ([§3 planning](https://github.com/satsgun/Skycast/wiki/05-%E2%80%90-SkyCast-%E2%80%94-Functional-Details#3-tool-planning--stage-2-plan), [§3a execution](https://github.com/satsgun/Skycast/wiki/05-%E2%80%90-SkyCast-%E2%80%94-Functional-Details#3a-execution--stage-3-execute)), [skycast roadmap (provider capabilities)](https://github.com/satsgun/Skycast/wiki/07-%E2%80%90-Skycast-%E2%80%94-Roadmap-(post%E2%80%90v1)#provider-capabilities), [ADR-0001](https://github.com/satsgun/Skycast/wiki/08-%E2%80%90-ADR%E2%80%900001:-Decompose-and-Plan-as-Separate-LLM-calls), [ADR-0005](https://github.com/satsgun/Skycast/wiki/12-%E2%80%90-ADR%E2%80%900005:-Code%E2%80%90Gen-Fallback-Execution-Environment-(e2b))

---

## Context

Skycast fetches weather data from Open-Meteo in v1. The roadmap, however, calls for multi-provider failover, provider selection by query, and multi-provider collation. If the agent, the tools, and the UI are written directly against Open-Meteo's API, every one of those roadmap items becomes a refactor of the whole stack rather than an additive change.

The question is where the boundary between provider-neutral logic and provider-specific logic sits, and what crosses it.

### Forces
- The agent (an LLM) reasons over whatever vocabulary the tools expose. If that vocabulary is Open-Meteo's (`temperature_2m`, WMO weather codes, `&hourly=` blocks), the agent is coupled to Open-Meteo and prompt engineering must be redone per provider.
- The UI selects icons from condition codes. If those are WMO codes, the UI is coupled to Open-Meteo too.
- Testing the agent against a live API is slow and nondeterministic; a fake provider would make the whole pipeline testable offline.
- Providers are not uniform — some geocode, some don't; they support different variables and forecast horizons.

### Options considered
- **A — Direct integration.** Tools call Open-Meteo directly; the agent sees Open-Meteo's data shapes. Simplest for v1, couples everything to one provider.
- **B — Provider-agnostic interface.** Generic tools expressed in domain vocabulary, backed by a `WeatherProvider` contract; Open-Meteo is one implementation behind it.

## Decision

**Adopt Option B: a provider-agnostic tool interface backed by a `WeatherProvider` contract.**

- Tools are **generic** and expressed in domain terms (`geocode_location`, `get_forecast` over `Location`, granularity, time window, and requested variables) — not provider parameters.
- All tool outputs are a **canonical normalized schema** (`Location`, `Forecast`/`WeatherReading` with fields like `timestamp`, `temperature`, `feels_like`, `precip_probability`, `wind_speed`, `condition_code`). The agent and UI see only this schema.
- Provider condition codes are mapped to a **canonical condition enum** (`CLEAR`, `CLOUDY`, `RAIN`, `STORM`, …) that drives icon selection.
- The `WeatherProvider` contract is the seam: `geocode()`, `fetch_forecast()`, and `capabilities()`. `OpenMeteoProvider` is the v1 implementation; all Open-Meteo specifics (URLs, variable-name mapping, WMO-code mapping, attribution, error-shape, request batching) live inside it and nowhere else.

The tool granularity is **several thin generic tools** rather than one fat parameterized tool, and the code-gen fallback [(ADR-0005)](https://github.com/satsgun/Skycast/wiki/12-%E2%80%90-ADR%E2%80%900005:-Code%E2%80%90Gen-Fallback-Execution-Environment-(e2b)) targets this interface — operating over a normalized `Forecast` — not the raw provider API.

## Rationale

- **The roadmap is the deciding force.** Failover, provider selection, and collation are only additive if the agent never sees provider differences. Option B makes adding a provider an exercise in implementing one class; Option A makes each a stack-wide refactor.
- **Collation requires normalization to already exist.** Merging readings from two providers is only coherent if they share a schema — the canonical `WeatherReading` is the precondition for that roadmap item.
- **`capabilities()` lets the planner reason about provider differences** rather than assuming uniformity, and enables provider selection ([ADR-0001's](https://github.com/satsgun/Skycast/wiki/08-%E2%80%90-ADR%E2%80%900001:-Decompose-and-Plan-as-Separate-LLM-calls) decomposition output feeds this).
- **Testability.** An `InMemoryProvider` returning fixed `Forecast` objects exercises the entire decompose→plan→execute→render path with zero network — directly serving the evaluation-harness goal.
- **Decoupled prompt engineering.** Because provider differences never reach the model, prompts are not redone per provider.

## Consequences

### Positive
- Multi-provider failover, selection, and collation become non-breaking additions.
- Whole pipeline testable offline against a fake provider.
- UI icon logic is provider-agnostic (written against the canonical enum).
- Provider-specific optimizations (e.g. Open-Meteo's comma-separated multi-coordinate batching) stay inside the adapter, invisible above the seam.

### Negative / costs
- One layer of indirection, and the up-front discipline of designing the canonical schema.
- **Schema-coverage risk:** the interface is only as expressive as the canonical schema. A future provider offering data outside it (air quality, marine, pollen) requires extending the canonical model, or that capability stays unreachable through the generic tools. Low-risk for v1's scope (current/hourly/daily + geocoding), but the thing to watch as scope grows.

### Follow-ups
- Define the canonical schema (`Location`, `Forecast`, `WeatherReading`, condition enum) explicitly as the agent-facing contract.
- Define the `ProviderCapabilities` shape so the planner can consume it.

## Notes

This ADR is the architectural backbone the [roadmap's entire provider-capabilities group](https://github.com/satsgun/Skycast/wiki/07-%E2%80%90-Skycast-%E2%80%94-Roadmap-(post%E2%80%90v1)#provider-capabilities) depends on, and the substrate [ADR-0005's](https://github.com/satsgun/Skycast/wiki/12-%E2%80%90-ADR%E2%80%900005:-Code%E2%80%90Gen-Fallback-Execution-Environment-(e2b)) code-gen fallback executes against.