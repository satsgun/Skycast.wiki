# ADR-0005: Code-Gen Fallback Execution Environment (e2b)

- **Status:** Accepted (roadmap; not implemented in v1)
- **Date:** 2026-06-28
- **Deciders:** Skycast architecture
- **Related:** [ADR-0002 (provider interface)](https://github.com/satsgun/Skycast/wiki/09-%E2%80%90-ADR%E2%80%900002:-Provider%E2%80%90Agnostic-Tool-Interface), [ADR-0004 (hosting)](https://github.com/satsgun/Skycast/wiki/11-%E2%80%90-ADR%E2%80%900004:-Frontend-Backend-Split,-Stack,-and-Hosting), [skycast roadmap (agent layer)](https://github.com/satsgun/Skycast/wiki/07-%E2%80%90-Skycast-%E2%80%94-Roadmap-(post%E2%80%90v1)#agent-layer), [skycast implementation notes (locked decisions)](https://github.com/satsgun/Skycast/wiki/06-%E2%80%90-SkyCast-%E2%80%94-Implementation-Notes#locked-decisions-feeding-the-adrs)

---

## Context

The tool strategy [ADR-0002](https://github.com/satsgun/Skycast/wiki/09-%E2%80%90-ADR%E2%80%900002:-Provider%E2%80%90Agnostic-Tool-Interface) is *several thin generic tools* with a **code-gen fallback**: when the predefined tools can't express a query (e.g. "how many hours next week is it above 35°C with wind under 10 km/h"), the LLM writes Python that operates over the provider-agnostic interface to compute the answer. This ADR decides **where that generated code runs**.

Running model-written code is a security decision, not a convenience one. The code is untrusted by construction — it is generated per query and not reviewed by a human before execution.

### Forces
- Generated code must not run in the application's own process or host: a bug or injection could read environment secrets, exhaust resources, or make arbitrary network calls.
- The backend [(ADR-0004)](https://github.com/satsgun/Skycast/wiki/11-%E2%80%90-ADR%E2%80%900004:-Frontend-Backend-Split,-Stack,-and-Hosting) is a stateless FastAPI service on Render; Render free web services have an ephemeral filesystem and are not a code-isolation sandbox.
- The fallback is a roadmap item, not v1 — so the decision should be recorded and designed for, but not built yet.

### Options considered
- **A — In-process execution** (e.g. `exec`) on the backend. Rejected outright: no isolation, full access to the app's secrets and network. Unacceptable for untrusted code.
- **B — Self-hosted sandbox** (containers/gVisor/Firecracker managed by us). Strong isolation but significant operational burden — building and securing a sandbox is a project in itself, disproportionate for a portfolio app.
- **C — Managed code-execution sandbox** purpose-built for AI-generated code [e2b](https://e2b.dev/). Isolated cloud sandboxes, designed for exactly this use case, with minimal operational overhead.

## Decision

**Adopt Option C: execute code-gen fallback code in an isolated [e2b](https://e2b.dev/) sandbox**, separate from the application runtime. Recorded now; **not implemented in v1**.

Generated code targets the **provider-agnostic interface** [ADR-0002](https://github.com/satsgun/Skycast/wiki/09-%E2%80%90-ADR%E2%80%900002:-Provider%E2%80%90Agnostic-Tool-Interface), operating over normalized `Forecast` objects — not raw Open-Meteo URLs — so the escape hatch stays provider-agnostic and schema-consistent.

## Rationale

- **Isolation is the whole point.** The decisive property is that untrusted generated code never touches the application process, its secrets, or its network. A purpose-built sandbox provides this without us hardening it ourselves.
- **Operational proportionality.** Self-hosting isolation (Option B) is a serious undertaking; a managed sandbox keeps the safe path cheap to adopt, matching the lightweight posture of the rest of the stack.
- **Consistency with the interface decision.** Pointing generated code at the provider-agnostic layer (not the raw API) means the fallback benefits from the same normalized schema and provider-neutrality as the tools, rather than reintroducing Open-Meteo coupling through the back door.
- **Deferral is safe.** Because the fallback is additive and bounded (it only triggers when tools can't express a query), recording the decision and designing the seam now — while building it later — carries no v1 cost.

## Consequences

### Positive
- Untrusted code execution is isolated from the application by construction.
- Minimal operational burden compared with self-hosted sandboxing.
- The fallback remains provider-agnostic, consistent with [ADR-0002](https://github.com/satsgun/Skycast/wiki/09-%E2%80%90-ADR%E2%80%900002:-Provider%E2%80%90Agnostic-Tool-Interface).

### Negative / costs
- An external dependency (e2b) and its own latency, cost, and failure modes added to the request path when the fallback triggers.
- A second execution environment to reason about and secure the boundary of (what the sandbox may access — it must reach the provider interface or its data, but nothing of the app's secrets).
- Network egress from the sandbox needs scoping so generated code can fetch weather data but not exfiltrate or reach arbitrary endpoints.

### Follow-ups (when implemented)
- Define exactly what the sandbox is given: the normalized data to compute over, or a constrained handle to the provider interface — and nothing else.
- Decide the trigger boundary: when does the planner choose the code-gen path over returning "I can't answer that"? (This is itself a small decision worth recording when built.)
- Scope sandbox network egress.

## Notes

This ADR sits on top of [ADR-0002](https://github.com/satsgun/Skycast/wiki/09-%E2%80%90-ADR%E2%80%900002:-Provider%E2%80%90Agnostic-Tool-Interface) (the interface the generated code targets) and alongside [ADR-0004](https://github.com/satsgun/Skycast/wiki/11-%E2%80%90-ADR%E2%80%900004:-Frontend-Backend-Split,-Stack,-and-Hosting) (the application's own hosting). It is the recorded answer to the "where does untrusted generated code execute" question raised during implementation review, and replaces the earlier placeholder of a deployment-only ADR.