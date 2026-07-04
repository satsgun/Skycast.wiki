# ADR-0003: Transport for Frontend↔Backend Communication

- **Status:** Accepted
- **Date:** 2026-06-28
- **Deciders:** Skycast architecture
- **Related:** skycast functional details ([§3a execution](https://github.com/satsgun/Skycast/wiki/05-%E2%80%90-SkyCast-%E2%80%94-Functional-Details#3a-execution--stage-3-execute), [§9 state inventory](https://github.com/satsgun/Skycast/wiki/05-%E2%80%90-SkyCast-%E2%80%94-Functional-Details#9-state-inventory-v1)), [skycast implementation notes](https://github.com/satsgun/Skycast/wiki/06-%E2%80%90-SkyCast-%E2%80%94-Implementation-Notes)

---

## Context

Skycast's frontend (TypeScript) communicates with its backend (FastAPI), which runs the agentic pipeline: decompose the query, plan tool calls, execute them against the weather provider, and synthesize an answer. The question is what transport carries this exchange.

The decision is not obvious because two functional requirements pull in different directions:

1. **Most of the contract is request/response.** A user submits a query; eventually an answer card comes back. Settings reads/writes, geocoding clarification round-trips, and error responses are all naturally modeled as discrete request/response calls.

2. **The thinking/tool-calling state is inherently progressive.** The UX (state inventory [§9](https://github.com/satsgun/Skycast/wiki/05-%E2%80%90-SkyCast-%E2%80%94-Functional-Details#9-state-inventory-v1)) specifies that while the agent works, the user sees steps appear incrementally: *understood → resolved locations → calling getForecast() → summarizing*. These steps become known one at a time over a multi-second window as the pipeline executes. This is a server-push pattern, not a request/response one.

A pure request/response design would have to *fake* the progressive reveal — either by withholding all steps until the pipeline finishes (defeating the purpose of the thinking state, which exists to build trust during the wait) or by polling the backend repeatedly for status (wasteful and laggy). Neither honors the designed UX.

### Options considered

**Option A — Plain REST (request/response only).**
One `POST /query` returns the finished answer. The thinking-state steps are either dropped, simulated client-side with fixed timing, or retrieved by polling a status endpoint.

**Option B — REST + Server-Sent Events (SSE) for the query path.**
Settings, geocoding, and other discrete operations stay REST. The query endpoint streams: the client opens an SSE connection and the backend emits pipeline events (`step`, `step`, …, `answer`, or `error`) as they occur.

**Option C — WebSocket for the query path.**
A full-duplex connection carries pipeline events. Bidirectional, supports client→server mid-stream messages.

**Option D — SSE-only (single endpoint, no REST).**
The query path streams over SSE, and every candidate REST operation is re-examined: settings live in browser storage and ride up as query context; disambiguation is a clarify-event that closes the stream followed by a fresh `/query`; the offline fallback is a browser-cached forecast. Nothing discrete remains for the backend to serve

---

## Decision

**Adopt Option D: SSE-only.**

- The backend exposes a single streaming `/query` endpoint and no REST. Settings (units, default location) live in browser storage and are sent up as query context; disambiguation is a `clarify` event closing the stream with a candidate tap opening a fresh `/query`; the offline fallback is a browser-cached last forecast.

---

## Rationale

**Why not plain REST (A).** It cannot honor the thinking-state UX without faking it. Client-side simulation with fixed timing is a lie about what the agent is doing — it would show "calling getForecast()" on a timer rather than when the call actually happens, which collapses the moment the pipeline genuinely stalls or a tool is slow. Polling is wasteful and adds latency to every step transition. The thinking state exists specifically to make real backend progress legible (per the "make tool calls legible" UX principle); simulating it contradicts the reason it exists.

**Why SSE over WebSocket (C).** The data flow during a query is overwhelmingly **one-directional**: server → client. The client sends one query to open the stream, then only listens. SSE fits this exactly and is markedly simpler than WebSocket: it runs over plain HTTP, reconnects automatically, needs no separate protocol upgrade or connection-lifecycle management, and is trivial to implement in FastAPI (an async generator) and consume in TypeScript (`EventSource`). WebSocket's full-duplex capability is unused capability here — it would add connection-management complexity and infrastructure considerations (proxies, load balancers, sticky sessions) to buy bidirectionality the query path doesn't need.

**Why SSE-only over SSE+REST.** Each candidate REST operation dissolved on inspection. Units are a pure presentation concern the backend never reads. Default location can be injected into query context by the FE. Disambiguation candidates already arrive with coordinates, so a tap needs no server round-trip. The offline cache doesn't survive Render's free-tier spin-down anyway, so it belongs in the browser. Collapsing to a single SSE endpoint is the strongest expression of the stateless-backend decision.


---

## Consequences

### Positive
- The thinking-state UX is honest: steps surface when the backend actually reaches them, preserving the trust-building purpose of the state.
- SSE keeps the streaming path on plain HTTP, so it deploys cleanly on standard hosting (relevant to the [deployment ADR](https://github.com/satsgun/Skycast/wiki/11-%E2%80%90-ADR%E2%80%900004:-Frontend-Backend-Split,-Stack,-and-Hosting)) without WebSocket-aware infrastructure.
- Clear seam: the event schema (`step`/`answer`/`error`) becomes a small, testable contract between FE and BE, independent of the agent internals that produce the events.

### Negative / costs
- SSE has practical limits worth noting: it is one-directional (acceptable here), and browsers cap concurrent SSE connections per origin (not a concern for this single-stream-at-a-time app).
- The backend query handler must be structured to **emit events incrementally** rather than return once — i.e. the pipeline is written as a generator yielding progress, not a function returning a final value. This shapes how the agent execution loop is built and should be established early rather than retrofitted.
- Browser-only settings mean that no cross-device sync (set units on laptop, not reflected on phone) — fine for v1 since there's no auth, but it's a tradeoff rather than a gap

### Follow-ups
- Define the SSE event schema explicitly (event types, payload shape for each) as the FE↔BE contract.
- Decide terminal-error semantics on the stream: an `error` event vs. closing the stream with an HTTP error — the former composes better with the in-conversation error states [(§6)](https://github.com/satsgun/Skycast/wiki/05-%E2%80%90-SkyCast-%E2%80%94-Functional-Details#6-error-handling), since the error needs to render as an agent turn, not a transport failure.
- Revisit if a future feature requires client→server mid-stream messaging (e.g. user cancels an in-flight query): that would reopen the WebSocket comparison, though SSE-plus-a-side-channel-REST-call often suffices.

---

## Notes

This ADR records a transport decision only. It does not constrain the agent pipeline design [(ADR-0001)](https://github.com/satsgun/Skycast/wiki/08-%E2%80%90-ADR%E2%80%900001:-Decompose-and-Plan-as-Separate-LLM-calls) or the provider interface [(ADR-0002)](https://github.com/satsgun/Skycast/wiki/09-%E2%80%90-ADR%E2%80%900002:-Provider%E2%80%90Agnostic-Tool-Interface), both of which sit behind the query handler regardless of how its output reaches the client. It does interact with the deployment ADR [(ADR-0005)](https://github.com/satsgun/Skycast/wiki/12-%E2%80%90-ADR%E2%80%900005:-Code%E2%80%90Gen-Fallback-Execution-Environment-(e2b)): SSE's plain-HTTP nature is one reason standard hosting suffices.