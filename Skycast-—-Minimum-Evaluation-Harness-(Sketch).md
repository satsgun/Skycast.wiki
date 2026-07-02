# Skycast — Minimum Evaluation Harness (Sketch)

A design sketch for the smallest evaluation harness that would make Skycast's agent pipeline measurable and regression-safe. This is the artifact the ADRs repeatedly justify themselves against ("serves the evaluation-harness goal") but that doesn't exist yet. Scope here is **what to measure and the dataset shape** — implementation and the actual prompts all come next and are out of scope for this sketch.

---

## The core idea
 
Two decisions made in the design turn out to make this harness possible and cheap, and the harness is essentially the act of taking advantage of those decisions and cashing them in:
 
- **[ADR-0001](https://github.com/satsgun/Skycast/wiki/08-%E2%80%90-ADR%E2%80%900001:-Decompose-and-Plan-as-Separate-LLM-calls) (decompose and plan as separate LLM calls)** means the pipeline's intermediate artifacts — the data-needs spec, the plan — are durable and independently inspectable. Each stage can be scored in isolation against its own ground truth, and a failure can be localized to decompose vs. plan vs. compose. A fused pipeline could only be scored end-to-end, as a black box.
- **[ADR-0002](https://github.com/satsgun/Skycast/wiki/09-%E2%80%90-ADR%E2%80%900002:-Provider%E2%80%90Agnostic-Tool-Interface) (`InMemoryProvider`)** replaces the live weather API with authored, fixed forecast data, so the one leg of the pipeline that should be deterministic actually is — no live API returning different numbers every hour, no network failures, and the freedom to construct adversarial conditions on demand.


So the design principle is: **evaluate per stage, not just end-to-end**, and feed every stage from **one rich golden case** that records the expected intermediate artifacts, not just input→output. One curated example exercises all four stages because what each stage should have produced has been written down in advance.
 
---

## What is real and what is mocked 

This is the distinction that determines whether the harness measures anything, so it's worth stating explicitly. There are **two independent axes**, and only _one_ of them is mocked:

- **The LLM calls (decompose, plan, compose) are REAL.** To evaluate the model's output, the model has to actually be invoked — mocking it would be scoring a fake. These stages are live, and — because a real model is non-deterministic — the *same query can produce slightly different output across runs*. That non-determinism is exactly why this is an evaluation harness and not an ordinary test suite (see the [variance](https://github.com/satsgun/Skycast/wiki/_new#non-determinism-and-variance-a-consequence-of-real-llm-calls) note below).
- **The weather provider is MOCKED (`InMemoryProvider`).** This stands in for the external data source only — not for the model's reasoning. It returns forecast data that's been *authored* ahead of time..

Mocking the provider does **not** mock the model's reasoning. Decomposition, planning, and synthesis are still produced by a real model thinking about a real query, so the model quality is genuinely being scored — not merely checking flow order. What the mock returns is a *known, stable forecast* feeding the answer stage, so the model's answer can be checked for consistency against the data without a live API changing the numbers from underneath.

**Why mock the provider at all, given that the model is what's being tested?**
1. **Stable ground truth.** A live API returns different numbers hourly, so "the correct answer" to "do I need an umbrella?" would flip day to day and the grounding checks would have nothing fixed to check against. The mock pins the forecast so the *expected answer* is knowable.
2. **No external flakiness.** Live APIs fail and rate-limit; a model eval shouldn't go red because Open-Meteo was down.
3. **Adversarial control.** Authored fixtures provide what the real weather won't — a forced 80%-precip evening, a heatwave, a genuinely ambiguous multi-match geocode — to test whether the model reasons correctly about conditions on demand.

---

## Full trace of one data point through all four stages

Concrete walk-through of the umbrella case, marking **real model** vs **mocked provider** at every step. This is the answer to "given a case whose Stage 1 has an *expected* decomposition, how do I get the *actual* decomposition?" — you get it by **calling the model**; the provider plays no part in Stage 1.

**Input:** the raw query `"do I need an umbrella in London this evening?"`, plus the case's authored fixture and per-stage expectations.

**Stage 1 — Decomposition → REAL LLM call.**
The (decomposition prompt + the query) is sent to the actual model. It returns an actual data-needs spec, e.g. `{locations: ["London"], granularity: hourly, time_window: 17:00–21:00, variables: ["precip_probability"], intent: decision}`. **That returned object *is* the "actual decomposition."** and can be scored against the case's `expect_decomposition`, field by field. `InMemoryProvider` is not touched — it has no role in this stage.

**Stage 2 — Planning → REAL LLM call.**
The *actual* spec from Stage 1 is fed into a second real model call (the planning prompt). It returns an actual plan, e.g. `[geocode_location("London"); then get_forecast(...)]`. This is scored against `expect_plan`'s invariants: geocode ordered before forecast? tool set correct? no redundant geocode? Still no provider call — planning decides *what* to call, it doesn't call anything.

**Stage 3 — Execution → MOCKED provider, NO model.**
Now `InMemoryProvider` enters. The plan's tool calls are dispatched, but the tools are backed by the mock: `geocode_location("London")` returns the authored canonical `London`, `get_forecast(...)` returns the authored `Forecast` with precip ~80% in the window. **No LLM, no network** — fully deterministic. This leg is "just integration testing," and its purpose is to hand Stage 4 a forecast that's exactly as *authored*, so the numbers are known ground truth downstream.

**Stage 4 — Composition → REAL LLM call.**
 The mocked, known forecast from Stage 3 becomes the input and is used to make a third real model call (the synthesis prompt) to compose the answer, e.g. `"Yes — bring an umbrella; there's an 80% chance of rain this evening in London."` This is scored two ways: the **grounding check**, which works *because the fixture is known to say 80%* — the answer can be asserted to recommend an umbrella and not contradict the data; and optionally an **LLM-as-judge** call rates the answer-first quality.

**Tally for one case:** Three real LLM calls (Stages 1, 2, 4), and one deterministic mocked-provider execution (Stage 3), scoring at each stage against fields authored in advance. The model is exercised for real at every probabilistic step; the mock only stands in for the weather API on the single leg that should be deterministic.

---

## What to measure, stage by stage

The stages differ sharply in how crisp their ground truth is. **Rigor should concentrate where ground truth is crisp, with honesty about where it isn't.**

### Stage 1 — Decomposition (crispest ground truth; highest-value metrics)

The data-needs spec is structured, so for each query the correct spec can be authored by hand and the model's output can be scored field by field:

- **Location extraction** — correct location(s) pulled, and correct "use default" flag when none is named. Exact match / set match per location.
- **Granularity** (current / hourly / daily) — a classification. Accuracy and a confusion matrix should be reported; the matrix shows *which* way it confuses (e.g. defaulting to current when hourly was implied).
- **Weather variables** — did it select the variables the answer actually depends on? This is **set precision/recall**: recall = did it include precip for an umbrella question; precision = did it avoid dragging in irrelevant variables. Both matter — under-fetching gives wrong answers, over-fetching inflates cost.
- **Response intent** (decision / multi-day / comparison) — classification accuracy.
- **Time-window resolution** — the genuinely fuzzy field. "This evening" → 17:00–21:00 is conventional, not canonical. A convention should be pinned in the ground truth and scored with a **tolerance** (bounds within ±1h), rather than demanding exact bounds — this field isn't as crisp as the others and shouldn't be treated as if it were.

This stage carries the most defensible numbers in the whole harness, *because* ADR-0001 split it out. 

### Stage 2 — Planning (constraint satisfaction, not exact match)

There can be more than one valid plan, so scoring shouldn't be against a single golden plan — that would punish correct-but-different plans. Instead,**invariants + tool set** should be checked:

- **Tool-set correctness** — the right set of tools chosen (set match).
- **Dependency order** — geocode-before-forecast respected whenever a named location is present (boolean constraint).
- **Parallelism** — independent forecasts (e.g. two cities in a comparison) planned as parallel, not needlessly serialized (structural check).
- **Step-skipping** — geocode correctly omitted when the location is already coordinates or the default (boolean).

Framing plan evaluation as constraint satisfaction rather than golden-output matching is the more correct stance — worth stating explicitly.

### Stage 3 — Execution (this is integration testing, *not* eval)

This is the mocked leg. With `InMemoryProvider`, execution is deterministic given a plan and involves **no model call** — so it isn't an LLM-quality evaluation at all. It's ordinary integration testing: the plan executes, canonical-schema objects come back, multi-match triggers the clarification flow [(§5)](https://github.com/satsgun/Skycast/wiki/05-%E2%80%90-SkyCast-%E2%80%94-Functional-Details#5-clarification--disambiguation), zero-match triggers the not-found error [(§6)](https://github.com/satsgun/Skycast/wiki/05-%E2%80%90-SkyCast-%E2%80%94-Functional-Details#6-error-handling). This stays clearly separate from the eval harness — there's nothing probabilistic here to measure, and its only job is to hand Stage 4 a *known* forecast so the answer's grounding has fixed ground truth.

### Stage 4 — Composition (soft ground truth; the hard one — split it in two)

The answer is natural language; it can't be exact-matched like a sentence. The evaluation is split:

- **Grounding check (programmatic, rigorous on a curated subset).** Because `InMemoryProvider` feeds *known* fixture data, it can be asserted that the answer is *consistent with that data*. If the fixture says 80% precip and the answer says "you won't need an umbrella," that's a detectable factual contradiction. For a curated subset, hard assertions can be encoded on answer properties — "given this fixture, the answer must recommend an umbrella," "must mention both cities," "must lead with the conclusion (answer-first)." This turns part of a soft-ground-truth problem back into crisp checks.
- **LLM-as-judge (for the genuinely subjective part).** For "does this directly answer the question, answer-first, without reciting data," a rubric-scored judge is the practical tool. **Its limits are worth stating honestly:** the judge is itself nondeterministic and biased, so its model/version should be pinned, it should be used more for relative comparison and regression than absolute truth, and it should be spot-checked against manual judgment on a subset. Treating the judge as an oracle would be the wrong move here.

### End-to-end — task success

A handful of full-pipeline cases (query in → answer out, `InMemoryProvider` fixed) to confirm the whole thing composes, reported as a simple task-success rate. This is the sanity layer on top of the per-stage scores, not a substitute for them.

---

## The golden dataset shape

The design insight being leaned on here: **one golden case is a rich object spanning all stages**, because the expected intermediate artifacts are recorded. This is only possible because the intermediates are durable (ADR-0001). Illustrative shape of a single case (a data structure, not an implementation):

```
case:
  id: umbrella_single_city
  query: "do I need an umbrella in London this evening?"

  # Stage 1 ground truth (data-needs spec)
  expect_decomposition:
    locations: ["London"]
    use_default_location: false
    granularity: hourly
    time_window: { start: "today 17:00", end: "today 21:00", tolerance_hours: 1 }
    variables_required: ["precip_probability"]      # scored as a set
    response_intent: decision

  # Stage 2 ground truth (plan invariants + tool set, NOT a golden plan)
  expect_plan:
    tool_set: ["geocode_location", "get_forecast"]
    must_satisfy: [geocode_before_forecast]
    must_not: [redundant_geocode]

  # Stage 3 fixture (what InMemoryProvider returns → deterministic execution)
  provider_fixture:
    geocode: { London: <single canonical Location> }
    forecast: <normalized Forecast with precip_probability ~80% in the window>

  # Stage 4 answer properties (programmatic grounding checks)
  expect_answer:
    must: [recommends_umbrella, leads_with_conclusion]
    must_be_consistent_with: provider_fixture
```

One case feeds all four stages. The work is the *curation* — authoring the expected intermediates — not volume.

**Category coverage** (mirror the query taxonomy from the functional spec; this is where the dataset earns its keep):

- Simple current conditions ("weather in Paris")
- Decision / judgment — the agentic ones ("umbrella?", "what should I wear?")
- Multi-day outlook ("this weekend")
- Multi-location comparison ("warmer in X or Y?")
- Time-window resolution stress cases ("this evening", "Tuesday morning")
- Default-location (no city named → uses the [§7](https://github.com/satsgun/Skycast/wiki/05-%E2%80%90-SkyCast-%E2%80%94-Functional-Details#7-settings-v1-subset) setting)
- Ambiguous location (multi-match → clarification flow, [(§5)](https://github.com/satsgun/Skycast/wiki/05-%E2%80%90-SkyCast-%E2%80%94-Functional-Details#5-clarification--disambiguation))
- Not-found location (zero-match → error, [(§6)](https://github.com/satsgun/Skycast/wiki/05-%E2%80%90-SkyCast-%E2%80%94-Functional-Details#6-error-handling))
- Code-gen-fallback class ("how many hours next week above 35°C with wind under 10 km/h") — even before the fallback is built, assert the planner *correctly routes to fallback* or returns an honest "can't answer," rather than fabricating

**Size:** kept small and deliberately curated — roughly 20–40 cases across these categories beats hundreds of shallow ones. The categories matter more than the count.

---

## Non-determinism and variance (a consequence of real LLM calls)

Because the model calls are real, a **single run is not a reliable score** — the same query can decompose slightly differently each time. So the harness should run each case **N times** (e.g. 5) and report *distributions*, not a single pass/fail: "variable-recall 0.95 ± 0.04 over 5 runs," "granularity accuracy 0.90." This matters for two reasons:

- A baseline built from one run is noise; it would lead to chasing phantom regressions caused by ordinary model variance rather than real prompt or model changes. Baselines must be built from the averaged N-run scores below.
- Measuring and reporting variance is itself part of what makes this an *evaluation* harness rather than a test suite — it's an acknowledgement that what's being tested is a **probabilistic system**, not a deterministic function.


(Mocked Stage 3 is exempt — it's deterministic, so one run suffices there.)

---

## Regression detection (the capability ADR-0001 exists to enable)

This is the point of the whole exercise — "catch regression when a prompt or model is changed." The harness runs as a suite that emits **an averaged score per stage** (over the N runs above), then:

- Commit a **baseline** score set.
- On any prompt edit or model swap, re-run and **diff against baseline**.
- Flag any per-stage drop beyond a threshold — set the threshold *above* the measured run-to-run variance, so ordinary noise doesn't trip it.
- Because scores are per-stage, a regression **localizes** — a drop in Stage 1 variable-recall after a prompt tweak points straight at the decomposition prompt, not the planner.


---

## Cost / latency instrumentation (a second artifact, nearly free)

Since the full pipeline runs on every eval case anyway, **per-call token counts and wall-clock latency** can be captured at the same time. This:

- Seeds the **cost/latency analysis** at almost no extra cost.
- **Empirically validates ADR-0001's central tradeoff** — the two-call approach's token/round-trip cost stops being an assertion and becomes a measured number.
- Sets up the **model-routing roadmap item** as an *evidence-backed* decision: route trivial queries to a cheap model, then use this harness to prove the quality score held while cost dropped. That is the "eval-backed architectural decision".

---

## What's being kept minimal (v1 of the harness)

- **Curate ~20–40 cases, not hundreds.** The expected-intermediates authoring is the real work; depth beats breadth.
- **Lead with programmatic checks.** Stages 1, 2, and the grounding subset of 4 are all crisp and deterministic — those should run first. LLM-as-judge for the subjective slice of Stage 4 comes *second*, once the cheap rigorous signal exists.
- **Don't eval Stage 3.** It's integration testing, and should be treated as such.
- **One provider fixture set.** `InMemoryProvider` with hand-authored `Forecast` objects — no live calls anywhere in the harness.

---

## What this one harness unlocks

Building this closes most of what's missing from the design so far:

- An **evaluation report** (methodology + the per-stage numbers).
- A **cost/latency note** (from the instrumentation above).
- A first cut of the **failure-modes catalogue** — the cases that fail *are* the catalogue of where the agent breaks, captured as data rather than recalled from memory.

_And once these ADRs have collided with what actually breaks in practice, there will be real material for the reflective lessons learned write-up._


---

## Next Steps

Everything probabilistic about *how* the stages are prompted — 
* the decomposition prompt, 
* the planning prompt, 
* the synthesis prompt, and 
* the LLM-as-judge rubric — needs to be authored. 


This sketch only defines the *targets* (what each stage must produce and how it's scored) and the *dataset shape*, not the prompts that hit them. _The whole value of evaluating per stage: it should clearly show which one of the prompts needs fixing when a number moves_.

---