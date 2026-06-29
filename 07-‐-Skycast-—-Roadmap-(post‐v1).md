Capabilities deferred beyond v1, grouped so dependencies read in order. Items within a group generally build on the ones above them. Companion to [skycast functional details](https://github.com/satsgun/Skycast/wiki/05-%E2%80%90-SkyCast-%E2%80%94-Functional-Details), [skycast implementation notes](https://github.com/satsgun/Skycast/wiki/06-%E2%80%90-SkyCast-%E2%80%94-Implementation-Notes), and the ADR set.

---
 
## Provider capabilities
 
These build on each other in sequence — each assumes the one before it is in place.
 
- **Multi-provider failover** behind the forecast-tool abstraction. Adding a second provider is implementing one `WeatherProvider` class; the agent and UI are unaffected because they sit above the provider seam. This is the entry point for everything else in this group.

- **Provider selection by query** — route a query to the provider best suited to answer it, using each provider's declared `capabilities()`. *Depends on multi-provider failover* (you need more than one provider wired in before you can select among them).

- **Multi-provider collation** — when several providers can answer, merge their normalized readings into a fuller, better-grounded picture. Works only because the canonical `WeatherReading` schema already normalizes provider responses into a common shape. *Depends on multiple providers being available.* Raises a genuine design question — how to reconcile disagreement between providers (average, prefer higher-confidence, show a range) — that is ADR-worthy when built.

## Agent layer
 
- **Model routing for decomposition** — route trivial queries to a small/cheap model and reserve high-end models for complex ones, to control token cost and latency ("avoid token-maxxing"). *Enabled by decompose/plan being separate LLM calls (ADR-0001)*: routing is per-call, so independent stages can each be routed to an appropriately-sized model. Also composes with provider selection in the planning stage.

- **Code-gen fallback execution in an e2b sandbox** — for queries the generic tools can't express, the LLM writes Python against the provider-agnostic interface, executed in an isolated [e2b](https://e2b.dev/) sandbox rather than in-process. Keeps untrusted generated code off the application runtime. Decision recorded; not implemented in v1.

## Platform features
 
- **Browser geolocation** ("use my current location") with permission and denied-permission states. Adds the input states excluded from v1.

- **Notifications** — rain alerts and a daily morning summary. Requires web-push infrastructure, which is why it is out of v1 scope.

- **Configurable session-persistence window** — make the 30-minute session window adjustable if it proves too short or long in real use.

## Ops (optional)
 
- **Render paid tier (~$6/mo)** to remove free-tier cold starts, if production-smooth demo behavior is wanted (no 30–60s spin-up hang on the first request after idle). Not a feature; recorded so the option is known rather than rediscovered later.

---
 
## Dependency summary
 
```
Provider capabilities:
  multi-provider failover
        └─> provider selection by query
        └─> multi-provider collation ──> (reconciliation strategy: ADR-worthy)
 
Agent layer:
  decompose/plan as separate calls (ADR-0001)
        └─> model routing for decomposition
  code-gen fallback ──> e2b sandbox execution
 
Platform features (independent):
  geolocation · notifications · configurable session window
 
Ops (independent, optional):
  Render paid tier (remove cold starts)
```
 