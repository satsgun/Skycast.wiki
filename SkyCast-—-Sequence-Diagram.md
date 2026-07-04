
## The Sequence



Time-ordered sequence diagram tracing the query through every stage, showing the SSE events streaming back and marking where the off-path REST endpoints would fire.

The Trace
--

1. FE opens the SSE stream with the query + session context.
1. Decompose (LLM) → the data-needs spec: `loc="Hyderabad"`, `gran=hourly`, `window≈13–15h`, `vars=[precip,temp,wind,cond]`, `intent=outdoor-decision`. First SSE step event streams back.
1. Plan (LLM) → the ordered two-call chain `geocode_location → get_forecast`, with the dependency noted. Second step event.
1. Execute → geocode first (1 match → coords, with the 0/>1 branch annotated), then forecast (with the provider-unreachable error branch annotated in red), each preceded by a step event. Provider seam normalizes WMO→enum.
1. Synthesize (LLM) → answer-first text + card data, and the annotation makes it explicit: intent is read from the data-needs spec that's been carried since stage ①. Then the SSE `answer` event, stream close (backend retains nothing), FE renders and appends to the 30-min session.

The bottom panel makes the REST API calls visual and explicit: `/settings` holds the default location (unused here — a city was named), `/cached` serves the offline fallback (unused — the provider responded).

<img alt="skycast-query-sequence" src="https://github.com/user-attachments/assets/31015956-2f03-4eaf-9f4e-adbc86b98e25" />

Disambiguation
--

**Request 1 — SSE** `/query` **(ambiguous), purple band**. Decompose extracts the spec (`loc="Springfield"`), plan+execute runs geocode, Open-Meteo returns 3 matches (IL, MO, MA). The branch note makes the key behavior explicit: `>1 match → DO NOT guess → emit clarification & stop`. The stream emits an SSE `clarification` event carrying the three candidates, then **closes** — with the note that, because the backend is stateless, the candidates are now held only by the FE.


**USER TAP — client-side only · no REST call**, **blue band.** The user taps "Springfield, Illinois", FE reads that candidate's coordinates and triggers a fresh `/query`. The FE stores the resolved location in the 30-min session.


**Request 2 — fresh SSE** `/query`, **green band**. A brand-new stream opens carrying the original intent **plus resolved coordinates**. The planner sees coords are already present and **skips the geocode step** — going straight to forecast → synthesize → answer. The geocode→forecast dependency is satisfied before the loop even starts.

<img alt="skycast-query-sequence-ambiguous" src="https://github.com/user-attachments/assets/1af089c7-7bb2-476b-93fd-9f615ea8ec82" />


Resolution
--


The bottom panel spells out the "why" — the design rationale for two requests rather than pausing one stream — which is the answer to the open question that the [ADR-0003 follow up flagged](https://github.com/satsgun/Skycast/wiki/10-%E2%80%90-ADR%E2%80%900003:-Transport-for-Frontend%E2%86%94Backend-Communication#follow-ups): That's the "clarification semantics on the stream"  — the clarification is a terminal stream event, not an in-stream pause.  
The resolution is that an ambiguous query emits a `clarification` event, closes the stream, and the user's tap starts a fresh `/query` carrying the resolved location. so the clarify/close/re-query loop is what keeps the backend stateless while still honoring ask-before-guessing.  



Note about the `/geocode-select` endpoint in the Bottom Panel
--


A [previous version](https://github.com/satsgun/Skycast/wiki/SkyCast-%E2%80%94-Sequence-Diagram/92652f814079210898ea67732f469d444659329e) used a Rest API endpoint called `/geocode-select` for disambiguation. After tracing out the actual data flow, this endpoint turned out to be redundant. In that [earlier version]((https://github.com/satsgun/Skycast/wiki/SkyCast-%E2%80%94-Sequence-Diagram/92652f814079210898ea67732f469d444659329e)), the _REST bridge_ was the `/geocode-select` endpoint; the current design removes it — the tap starts a fresh `/query` in a new SSE connection, reusing the original intent with the user resolved location.


