# ADR-0004: Frontend/Backend Split, Stack, and Hosting

- **Status:** Accepted
- **Date:** 2026-06-28
- **Deciders:** Skycast architecture
- **Related:** [ADR-0003 (REST + SSE transport)](https://github.com/satsgun/Skycast/wiki/10-%E2%80%90-ADR%E2%80%900003:-Transport-for-Frontend%E2%86%94Backend-Communication), skycast functional details ([§7 settings](https://github.com/satsgun/Skycast/wiki/05-%E2%80%90-SkyCast-%E2%80%94-Functional-Details#7-settings-v1-subset), [§8 session](https://github.com/satsgun/Skycast/wiki/05-%E2%80%90-SkyCast-%E2%80%94-Functional-Details#8-session)), [skycast implementation notes](https://github.com/satsgun/Skycast/wiki/06-%E2%80%90-SkyCast-%E2%80%94-Implementation-Notes)

---

## Context

Skycast needs a client and a server. The client renders the conversational UI and its state inventory [(§9)](https://github.com/satsgun/Skycast/wiki/05-%E2%80%90-SkyCast-%E2%80%94-Functional-Details#9-state-inventory-v1); the server runs the agent pipeline and talks to the weather provider. This ADR records the stack, the split between client and server, and where each is hosted. Transport between them is decided separately in [ADR-0003 (REST + SSE)](https://github.com/satsgun/Skycast/wiki/10-%E2%80%90-ADR%E2%80%900003:-Transport-for-Frontend%E2%86%94Backend-Communication).

### Relevant prior decisions
- **Session state lives in the frontend** (30-minute window, [§8](https://github.com/satsgun/Skycast/wiki/05-%E2%80%90-SkyCast-%E2%80%94-Functional-Details#8-session)). The backend is therefore **stateless** — each query carries its own conversation context up from the client. No server-side session store or database is required.
- **Transport is REST + SSE** [ADR-0003](https://github.com/satsgun/Skycast/wiki/10-%E2%80%90-ADR%E2%80%900003:-Transport-for-Frontend%E2%86%94Backend-Communication): discrete operations over REST, the streaming query path over Server-Sent Events.

### Options considered
- **A — Single full-stack framework** (e.g. Next.js) serving both UI and backend logic.
- **B — Single Python app** with server-rendered UI and FastAPI.
- **C — Separate TypeScript frontend and FastAPI backend**, deployed independently.

## Decision

**Adopt Option C: a TypeScript frontend and a FastAPI backend, deployed separately — frontend to Vercel, backend to Render.**

- **Frontend:** lightweight TypeScript, deployed to **Vercel**.
- **Backend:** FastAPI (Python), deployed to **Render** as a web service.
- **Transport:** REST + SSE per [ADR-0003](https://github.com/satsgun/Skycast/wiki/10-%E2%80%90-ADR%E2%80%900003:-Transport-for-Frontend%E2%86%94Backend-Communication).

## Rationale

- **The agent pipeline is Python-centric.** Decomposition, planning, the provider interface [(ADR-0002)](https://github.com/satsgun/Skycast/wiki/09-%E2%80%90-ADR%E2%80%900002:-Provider%E2%80%90Agnostic-Tool-Interface), and the future code-gen path [(ADR-0005)](https://github.com/satsgun/Skycast/wiki/12-%E2%80%90-ADR%E2%80%900005:-Code%E2%80%90Gen-Fallback-Execution-Environment-(e2b)) all live most naturally in Python. FastAPI keeps the backend in one language with first-class async support, which matters for the SSE streaming path (an async generator yielding pipeline events). This argues against Option A's JS backend.
- **The UI is genuinely a separate concern** with its own state (the 30-minute session, settings, the conversational state inventory). A TypeScript SPA is the right tool, and a server-rendered Python UI (Option B) would fit the rich interactive states poorly.
- **The split matches the platforms' strengths.** Vercel is optimized for frontend/TypeScript deployment; Render is built for persistent backend processes. Deploying the frontend to Vercel and the backend to Render is the conventional pairing for exactly this shape of app.
- **Stateless backend makes the split cheap.** Because session lives in the FE, the backend needs no database, no sticky sessions, and no shared state — it can be a plain stateless web service, which is the simplest thing to deploy and scale, and sidesteps Render's free-tier Postgres expiry entirely.
- **SSE keeps the streaming path on plain HTTP**, so it deploys on Render's standard web service without WebSocket-aware infrastructure.

## Consequences

### Positive
- Clean language/concern separation: TypeScript owns presentation and session; Python owns agent logic.
- No server-side session store or database to operate.
- Each side deploys, scales, and is reasoned about independently.

### Negative / costs
- Two deploy targets and a cross-origin boundary (CORS configuration between Vercel and Render).
- **The frontend must send accumulated conversation context with each query** for follow-ups to work within the 30-minute window, since the backend remembers nothing. This is a contract detail to establish early (it also shapes the SSE query request payload in ADR-0003), not retrofit.
- Session context is lost on hard refresh / tab close unless the frontend persists it (e.g. to browser storage within the 30-minute window) — a frontend implementation concern created by the FE-owns-session decision.

### Render free-tier caveat (documented limitation, not a blocker)
- Render free web services spin down after ~15 minutes of inactivity and take ~30–60 seconds to cold-start on the next request. For a portfolio/demo deployment this is an accepted tradeoff.
- **SSE does not keep the service warm:** the idle timer counts inbound traffic, and an open SSE stream is server→client only, so it sends no inbound traffic to reset the timer. Do not rely on a held-open stream to prevent spin-down.
- If the service is asleep when a query arrives, the cold-start delay precedes any SSE output, so the user sees the platform's spin-up page rather than the designed thinking-state UI for that first request. The thinking-state UX assumes a warm backend.
- Removing cold starts entirely is a paid-tier upgrade (~$6/mo), recorded as an optional ops item in the roadmap rather than adopted for v1.

## Notes

This ADR depends on [ADR-0003](https://github.com/satsgun/Skycast/wiki/10-%E2%80%90-ADR%E2%80%900003:-Transport-for-Frontend%E2%86%94Backend-Communication) for transport and is depended on by [(ADR-0005)](https://github.com/satsgun/Skycast/wiki/12-%E2%80%90-ADR%E2%80%900005:-Code%E2%80%90Gen-Fallback-Execution-Environment-(e2b)), which adds the code-gen execution environment (e2b) alongside this hosting model.