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

---

## Decision

**Adopt Option B: REST for discrete operations, plus SSE for the streaming query path.**

- Discrete operations (`GET/PUT /settings`, geocoding disambiguation selection, cached-data retrieval) remain ordinary REST endpoints.
- The primary query path is an SSE stream. The backend emits a typed sequence of events as the pipeline runs: one event per pipeline step for the thinking state, a terminal `answer` event carrying the composed response and forecast data, or a terminal `error` event for the failure states.

---

## Rationale

**Why not plain REST (A).** It cannot honor the thinking-state UX without faking it. Client-side simulation with fixed timing is a lie about what the agent is doing — it would show "calling getForecast()" on a timer rather than when the call actually happens, which collapses the moment the pipeline genuinely stalls or a tool is slow. Polling is wasteful and adds latency to every step transition. The thinking state exists specifically to make real backend progress legible (per the "make tool calls legible" UX principle); simulating it contradicts the reason it exists.

**Why SSE over WebSocket (C).** The data flow during a query is overwhelmingly **one-directional**: server → client. The client sends one query to open the stream, then only listens. SSE fits this exactly and is markedly simpler than WebSocket: it runs over plain HTTP, reconnects automatically, needs no separate protocol upgrade or connection-lifecycle management, and is trivial to implement in FastAPI (an async generator) and consume in TypeScript (`EventSource`). WebSocket's full-duplex capability is unused capability here — it would add connection-management complexity and infrastructure considerations (proxies, load balancers, sticky sessions) to buy bidirectionality the query path doesn't need.

**Why keep REST for everything else.** Settings and disambiguation are genuinely request/response; modeling them as streams would be needless ceremony. Mixing transports by fit — REST where discrete, SSE where progressive — keeps each interaction as simple as its nature allows. This is the separation-of-concerns principle applied at the transport layer.

---

## Consequences

### Positive
- The thinking-state UX is honest: steps surface when the backend actually reaches them, preserving the trust-building purpose of the state.
- SSE keeps the streaming path on plain HTTP, so it deploys cleanly on standard hosting (relevant to the [deployment ADR](https://github.com/satsgun/Skycast/wiki/11-%E2%80%90-ADR%E2%80%900004:-Frontend-Backend-Split,-Stack,-and-Hosting)) without WebSocket-aware infrastructure.
- Clear seam: the event schema (`step`/`answer`/`error`) becomes a small, testable contract between FE and BE, independent of the agent internals that produce the events.

### Negative / costs
- Two transport styles in one app — a small added surface. Mitigated by the clean split (only the query path streams).
- SSE has practical limits worth noting: it is one-directional (acceptable here), and browsers cap concurrent SSE connections per origin (not a concern for this single-stream-at-a-time app).
- The backend query handler must be structured to **emit events incrementally** rather than return once — i.e. the pipeline is written as a generator yielding progress, not a function returning a final value. This shapes how the agent execution loop is built and should be established early rather than retrofitted.

### Follow-ups
- Define the SSE event schema explicitly (event types, payload shape for each) as the FE↔BE contract.
- Decide terminal-error semantics on the stream: an `error` event vs. closing the stream with an HTTP error — the former composes better with the in-conversation error states [(§6)](https://github.com/satsgun/Skycast/wiki/05-%E2%80%90-SkyCast-%E2%80%94-Functional-Details#6-error-handling), since the error needs to render as an agent turn, not a transport failure.
- Revisit if a future feature requires client→server mid-stream messaging (e.g. user cancels an in-flight query): that would reopen the WebSocket comparison, though SSE-plus-a-side-channel-REST-call often suffices.

---

## Notes

This ADR records a transport decision only. It does not constrain the agent pipeline design [(ADR-0001)](https://github.com/satsgun/Skycast/wiki/08-%E2%80%90-ADR%E2%80%900001:-Decompose-and-Plan-as-Separate-LLM-calls) or the provider interface [(ADR-0002)](https://github.com/satsgun/Skycast/wiki/09-%E2%80%90-ADR%E2%80%900002:-Provider%E2%80%90Agnostic-Tool-Interface), both of which sit behind the query handler regardless of how its output reaches the client. It does interact with the deployment ADR [(ADR-0005)](https://github.com/satsgun/Skycast/wiki/12-%E2%80%90-ADR%E2%80%900005:-Code%E2%80%90Gen-Fallback-Execution-Environment-(e2b)): SSE's plain-HTTP nature is one reason standard hosting suffices.