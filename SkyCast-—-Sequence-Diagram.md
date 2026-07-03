
***
Time-ordered sequence diagram tracing the query through every stage, showing the SSE events streaming back and marking where the off-path REST endpoints would fire.

The trace:

1. FE opens the SSE stream with the query + session context.
1. Decompose (LLM) → the data-needs spec: `loc="Hyderabad"`, `gran=hourly`, `window≈13–15h`, `vars=[precip,temp,wind,cond]`, `intent=outdoor-decision`. First SSE step event streams back.
1. Plan (LLM) → the ordered two-call chain `geocode_location → get_forecast`, with the dependency noted. Second step event.
1. Execute → geocode first (1 match → coords, with the 0/>1 branch annotated), then forecast (with the provider-unreachable error branch annotated in red), each preceded by a step event. Provider seam normalizes WMO→enum.
1. Synthesize (LLM) → answer-first text + card data, and the annotation answers your question inline: intent is read from the data-needs spec that's been carried since stage ①. Then the SSE `answer` event, stream close (backend retains nothing), FE renders and appends to the 30-min session.

The bottom panel makes the REST API calls visual and explicit: `/settings` holds the default location (unused here — a city was named), `/geocode-select` resolves ambiguity (unused — Hyderabad is one match), `/cached` serves the offline fallback (unused — the provider responded).


<img width="2250" height="1200" alt="skycast-query-sequence" src="https://github.com/user-attachments/assets/499bf62c-b670-4aa0-a231-17e65e68ad7c" />
