# ADR-0001: Decompose and Plan as Separate LLM Calls
 
- **Status:** Accepted
- **Date:** 2026-06-28
- **Deciders:** Skycast architecture
- **Related:** skycast functional details [§2 decomposition](https://github.com/satsgun/Skycast/wiki/SkyCast-%E2%80%94-Functional-Details#2-query-understanding--stage-1-decomposition), [§3 planning](https://github.com/satsgun/Skycast/wiki/SkyCast-%E2%80%94-Functional-Details#3-tool-planning--stage-2-plan), skycast roadmap [model routing](https://github.com/satsgun/Skycast/wiki/Skycast-%E2%80%94-Roadmap-(post%E2%80%90v1)#agent-layer), [ADR-0002 (provider interface)](https://github.com/satsgun/Skycast/wiki/09-%E2%80%90-ADR%E2%80%900002:-Provider%E2%80%90Agnostic-Tool-Interface)
---
 
## Context
 
The Skycast agent pipeline has three stages: **decompose** the natural-language query into a provider-neutral data-needs spec [(§2)](https://github.com/satsgun/Skycast/wiki/05-%E2%80%90-SkyCast-%E2%80%94-Functional-Details#2-query-understanding--stage-1-decomposition), **plan** that spec into an ordered set of tool calls [(§3)](https://github.com/satsgun/Skycast/wiki/05-%E2%80%90-SkyCast-%E2%80%94-Functional-Details#3-tool-planning--stage-2-plan), and **execute** the plan [(§3a)](https://github.com/satsgun/Skycast/wiki/05-%E2%80%90-SkyCast-%E2%80%94-Functional-Details#3a-execution--stage-3-execute). The conceptual separation of decompose and plan is settled. What this ADR decides is the *implementation*: are decompose and plan two distinct LLM calls, or one fused call that emits a tool plan directly from the raw query?
 
This was deliberately left open in the functional spec because there is a real tradeoff:
 
- **Fused (one call):** lower latency (one round-trip), fewer tokens, less orchestration code. Genuinely cheaper per query.
- **Separate (two calls):** higher latency and token cost, more orchestration — but each stage becomes an independently inspectable, independently testable, independently routable artifact.
In isolation, the fused approach is the cheaper default. The decision turns on what the roadmap requires.
 
## Decision
 
**Implement decompose and plan as two separate LLM calls.**
 
The query is decomposed into a data-needs spec by one call; that spec is planned into tool calls by a second call (or stage). The data-needs spec is a durable intermediate artifact, not a hidden internal step.
 
## Rationale
 
The separation is justified not by tidiness but by three concrete capabilities — two on the roadmap, one a stated portfolio goal — that fusion would foreclose:
 
1. **Model routing [(roadmap, agent layer)](https://github.com/satsgun/Skycast/wiki/Skycast-%E2%80%94-Roadmap-(post%E2%80%90v1)#agent-layer).** Routing trivial queries to a small/cheap model and reserving high-end models for complex ones is a *per-call* optimization. With separate stages, decomposition and planning can each be routed to an appropriately-sized model independently. A fused call cannot be routed this way — the entire query+plan generation happens in one completion on one model. Choosing fusion now would mean un-fusing later to enable routing, which is exactly the kind of reversal an ADR exists to prevent.
2. **Evaluation rigor (portfolio goal).** Two calls yield two independently testable artifacts. The decomposition output (the data-needs spec) can be asserted against ground truth in isolation, separately from the plan it produces. Fused, only the combined output is observable, making per-stage ground truth and regression testing much harder. This directly serves the evaluation-harness objective.
3. **Provider selection [(roadmap, provider capabilities)](https://github.com/satsgun/Skycast/wiki/07-%E2%80%90-Skycast-%E2%80%94-Roadmap-(post%E2%80%90v1)#provider-capabilities).** Choosing the best provider for a query is naturally a planning-stage concern. A clean decompose→plan boundary gives provider selection a well-defined input (the data-needs spec) to reason over, rather than entangling it with query interpretation.
## Consequences
 
### Positive
- Model routing, per-stage evaluation, and provider selection are all enabled without future refactoring.
- The data-needs spec becomes a stable contract between query understanding and tool planning, insulating each from changes in the other.
- Debugging is easier: a wrong answer can be localized to decomposition vs. planning vs. execution.
### Negative / costs
- **Two round-trips and more tokens per query** — paid on every request, in v1, *before* the roadmap features that justify it exist. This is the honest cost: the price is paid up front, while the payoff (routing, provider selection) is partly deferred. It is accepted because it buys immediate evaluability and avoids a near-certain future refactor.
- More orchestration code than a single fused call.
### Mitigations
- The two stages may later be selectively fused for query classes where the cost matters and none of the three justifying capabilities apply — but the default is separation, and any such fusion would be a deliberate, measured exception rather than the architecture.
## Notes
 
This ADR interacts with the [roadmap's model-routing item](https://github.com/satsgun/Skycast/wiki/07-%E2%80%90-Skycast-%E2%80%94-Roadmap-(post%E2%80%90v1)#agent-layer) (which it enables) and with [ADR-0002's provider interface](https://github.com/satsgun/Skycast/wiki/09-%E2%80%90-ADR%E2%80%900002:-Provider%E2%80%90Agnostic-Tool-Interface) (provider selection reads the decomposition output). It does not constrain the transport [(ADR-0003)](https://github.com/satsgun/Skycast/wiki/10-%E2%80%90-ADR%E2%80%900003:-Transport-for-Frontend%E2%86%94Backend-Communication) or deployment ([ADR-0004](https://github.com/satsgun/Skycast/wiki/11-%E2%80%90-ADR%E2%80%900004:-Frontend-Backend-Split,-Stack,-and-Hosting)/[0005](https://github.com/satsgun/Skycast/wiki/12-%E2%80%90-ADR%E2%80%900005:-Code%E2%80%90Gen-Fallback-Execution-Environment-(e2b))).
 
