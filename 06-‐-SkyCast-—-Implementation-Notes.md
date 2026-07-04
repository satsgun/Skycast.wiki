# Skycast — Implementation Notes
 
Companion to [skycast functional details](https://github.com/satsgun/Skycast/wiki/05-%E2%80%90-SkyCast-%E2%80%94-Functional-Details) and [skycast ux design](https://github.com/satsgun/Skycast/wiki/03-%E2%80%90-SkyCast-%E2%80%94-UX-Design). This document captures 
1. the provider-agnostic tool architecture and
1. a few notes on implementation

## Provider-agnostic tool architecture
 
### Core idea
 
The agent never talks to any weather data provider. It talks to a stable set of **generic weather tools** — an interface — whose signatures are expressed in domain terms (locations, time windows, weather variables), not provider terms. Behind that interface sits a **provider adapter** that translates each generic call into provider-specific requests and normalizes the response back into a provider-neutral shape. Open-Meteo is the first implementation behind that contract.
 
```
      ┌─────────────┐
      │    Agent    │  decompose → plan → execute
      └──────┬──────┘
             │ calls generic tools (domain vocabulary)
             ▼
┌─────────────────────────┐
│      Tool Interface     │  geocode_location, get_forecast, ...
│   (provider-agnostic)   │  stable signatures + normalized return types
└────────────┬────────────┘
             │ delegates to the active provider
             ▼
┌─────────────────────────┐
│     WeatherProvider     │  ← abstract contract
│    ─────────────────    │
│    OpenMeteoProvider    │  ← v1 implementation
│    (future: others)     │
└────────────┬────────────┘
             │ HTTP
             ▼
        Open-Meteo API
```
 
The load-bearing seam is the `WeatherProvider` contract. Everything above it is written once and never changes when a provider is added or swapped; everything below it is per-provider.

### What "generic" means concretely
 
Each tool is defined by three provider-neutral things:
 
**1. A domain-vocabulary signature** — accepts and returns concepts that exist in any weather provider:
 
| Generic tool | Conceptual input | Conceptual output |
|:---|:---:|---:|
| `geocode_location` | place name string | list of `Location` (name, region, country, coords, population) |
| `get_forecast` | `Location` + granularity (current/hourly/daily) + time window + requested variables | normalized `Forecast` (time-stamped readings + units metadata) |
 
Absent by design: bare `latitude`/`longitude` floats, Open-Meteo variable strings like `temperature_2m`, `&hourly=` block selection. That is provider dialect and lives below the seam.
 
**2. A normalized return type** The adapter maps provider responses into a **canonical schema** the agent always sees, e.g. a `WeatherReading` with `timestamp`, `temperature`, `feels_like`, `precip_probability`, `wind_speed`, `condition_code`. The agent reasons over the canonical schema and never learns any provider's field names. Swapping providers cannot break the agent because the agent never saw the difference.
 
**3. A canonical condition vocabulary** — provider condition codes (Open-Meteo uses WMO weather codes) are mapped into a single internal enum (`CLEAR`, `CLOUDY`, `RAIN`, `STORM`, …) that drives icon selection. This keeps the UI layer provider-agnostic: icon mapping is written against the canonical enum, not WMO codes.

### The provider contract
 
`WeatherProvider` defines the minimum surface every provider must implement:
 
- `geocode(name) -> list[Location]` — resolve a name to candidate locations.
- `fetch_forecast(location, granularity, window, variables) -> Forecast` — return normalized readings.
- `capabilities() -> ProviderCapabilities` — declare what the provider supports (max forecast days, available variables, whether it geocodes, rate limits).
`capabilities()` matters because providers are not uniform — some don't geocode and would be paired with a separate geocoder. Declaring capabilities lets the planner reason about what's possible and fail gracefully when a query needs something the active provider can't do.

### Where Open-Meteo specifics are confined
 
Everything provider-specific lives inside `OpenMeteoProvider` and nowhere else:
 
- Base URLs (`api.open-meteo.com/v1/forecast`, `geocoding-api.open-meteo.com/v1/search`) and the split between geocoding and forecast hosts.
- Variable-name mapping: canonical `temperature` → `temperature_2m`, `precip_probability` → `precipitation_probability`, etc.
- Block selection: "current conditions" sets `current=`, intraday sets `hourly=` with a time filter, multi-day sets `daily=`.
- WMO weather-code → canonical condition enum mapping.
- Unit handling, the CC-BY 4.0 attribution requirement, and Open-Meteo's error-response shape (`{"error": true, "reason": "..."}`).
- The multi-location optimization: Open-Meteo accepts comma-separated coordinate lists in one request, so the adapter *may* collapse a parallel-forecast plan into a single HTTP call — invisibly, above the seam the agent still planned N logical calls.

### What it costs and what it buys
 
**Cost:** one layer of indirection and the discipline of designing a canonical schema up front.
 
**Buys:**
- Failover and multi-provider become **non-breaking additions** (the v1 roadmap item): adding a provider is implementing one class, not refactoring the agent.
- The agent and UI become **testable against a fake provider** — an `InMemoryProvider` returning fixed `Forecast` objects exercises the entire decompose→plan→execute→render path with zero network. Directly serves the evaluation-harness goal.
- **Provider differences never reach the model**, so prompt engineering isn't redone per provider.

**Note:** a provider-agnostic interface is only as good as the canonical schema's coverage. A future provider offering something outside the schema (air quality, marine, pollen) requires extending the canonical model or that capability stays unreachable. V1  scope is current/hourly/daily + geocoding 

### Locked decisions feeding the ADRs
 
- **Several thin generic tools** rather than one fat parameterized tool — thinness is about how much each call decides, independent of provider.
- **Code-gen as fallback** when tools can't express a query — generated code targets the *provider-agnostic interface* (operates over a normalized `Forecast`), not raw Open-Meteo URLs, keeping the escape hatch provider-agnostic and schema-consistent.
     - Code-gen fallback execution in an e2b sandbox — the LLM writes Python against the provider-agnostic interface, executed in an isolated [e2b](https://e2b.dev/) sandbox rather than in-process, keeping untrusted generated code off the application runtime. Decision recorded; not implemented in v1 (see ADR-0005).