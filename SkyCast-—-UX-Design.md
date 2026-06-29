Welcome to the Skycast wiki!

# Skycast — Agentic Weather App UX Design Principles

A short design doc capturing the UX principles behind the Skycast mockups. Skycast is a web-based weather app where the input is a natural-language question and the output is an agent-reasoned answer backed by glanceable forecast data.

The premise: a weather app stops being a dashboard and becomes an agent. That shift changes what "good UX" means. The principles below are the ones the mockups are built to demonstrate, each with the rationale and the concrete UI moves that express it.

---

## 1. Lead with the answer, not the data

<p align="center">
<img width="420" height="300" alt="Primary query response: the agent answers "Likely yes" before showing the forecast card and hourly strip, with the 6 PM rain hour highlighted." src="https://github.com/user-attachments/assets/3f27717f-a5d9-4e04-99d6-3cbe7ac73ad7"/>
</p>

**Principle.** The agent responds to the *question that was asked*, not the question "what is the weather." It surfaces a decision or conclusion first, then shows the supporting forecast underneath.

**Why.** A natural-language query like "do I need an umbrella this evening?" is a request for a judgment, not a data dump. A traditional weather UI forces the user to read the numbers and draw their own conclusion. An agent that already did the reasoning is the entire value proposition; burying the conclusion under a grid of figures throws that value away.

**How it shows up in the mockups.**
- The primary response opens with "Likely yes" before any temperature or icon appears.
- The multi-day response opens with the *exception* ("Sunday brings afternoon showers"), not a neutral five-day recital — it tells the user the one thing that changes their plans.
- Supporting data (current conditions, hourly strip, daily cards) sits below the sentence as evidence, not as the headline.

**Tension to manage.** Leading with a conclusion means the agent is on the hook for being right. The supporting data must always be visible so the user can audit the claim — the answer is a summary of the data shown, never a replacement for it.

---

## 2. Tie the visual to the question

<p align="center">
<img width="420" height="300" alt="Multi-day forecast: the agent leads with the Sunday-showers exception and highlights only the Sunday card in the daily strip." src="https://github.com/user-attachments/assets/a74c4b30-6af7-486d-bb2f-8d875aecfed6"/>
</p>


**Principle.** When the answer is about a specific moment in time, that moment is visually pulled out of the surrounding timeline.

**Why.** The forecast strip serves two jobs at once: it gives context (the whole evening / the whole weekend) and it answers the question (the 6 PM rain / Sunday). Highlighting the relevant slice lets the eye confirm the text claim in one glance, reinforcing the answer instead of making the user hunt for it.

**How it shows up in the mockups.**
- In the hourly strip, the 6 PM cell — the hour the rain arrives — is the only one with a filled background.
- In the multi-day strip, Sunday is the only highlighted card.
- The highlight color matches the accent used in the answer sentence, so text and visual are visibly the same thread.

---

## 3. Make tool calls legible

<p align="center">
<img width="420" height="300" alt="Thinking state: completed steps show checkmarks, the active getForecast() call is highlighted and named, and the final step is dimmed." src="https://github.com/user-attachments/assets/f86c9acf-8f8a-4b12-b624-9aee9b6808fa"/>
</p>

**Principle.** While the agent fetches live data, it shows its work: which steps are done, which tool is running right now, and what comes next.

**Why.** An agent that invents weather is worse than useless. The thinking state is where the app earns trust that the numbers are real and current. Showing the actual function call and its arguments (`getForecast()` · 2 locations) signals "I am querying a live source," which a spinner alone cannot. It also sets honest expectations about latency for multi-step requests.

**How it shows up in the mockups.**
- Completed steps get success checkmarks with their resolved values ("Resolved locations · Hyderabad, Bangalore").
- The active step is highlighted and animated, naming the real tool and its arguments.
- Upcoming steps are listed but dimmed, so the user can see the shape of the whole plan.

**Tension to manage.** Legibility must not become noise. The step list stays short and uses plain language for the reasoning steps; only the genuine tool call exposes a function name. The goal is confidence, not a debug log.

---

## 4. Never dead-end on an error

<p align="center">
<img width="420" height="300" alt="Two error states: a user-correctable location-not-found error with suggestion chips, and a system service-offline error with retry and cached fallback." src="https://github.com/user-attachments/assets/c95ac85c-1431-4ba2-a324-f89706ef836e"/>
</p>


**Principle.** Every failure state offers a next action. The app distinguishes errors the user can fix from errors the system must own, and responds differently to each.

**Why.** "Couldn't find that location" and "the forecast API is down" are different problems with different fixes, and collapsing them into one generic error message helps no one. A user-correctable error should hand the user the correction; a system error should reassure, preserve any value still available, and offer recovery — without making the user feel they did something wrong.

**How it shows up in the mockups.**
- **Location not found** (user-correctable): the agent admits it couldn't resolve the name and offers fuzzy-matched suggestions as one-tap chips ("Atlanta," "Atlantic City"), turning a dead end into a near-miss correction.
- **Service offline** (system error): the agent stays calm, surfaces data freshness ("last data from 8 minutes ago"), and offers both a retry and a cached fallback — so the user is never left with nothing.
- Error severity is encoded consistently: a neutral status pill for the correctable case, a danger-colored pill and border for the system outage.

---

## 5. Always offer a continuation path

<p align="center">
<img width="420" height="300" alt="Empty / first-load state: current conditions shown immediately, with four starter-question chips that teach the agent's range." src="https://github.com/user-attachments/assets/e082e2eb-5660-4f90-af54-3ba4dda22587" />
</p>

**Principle.** Every response ends with a way to keep the conversation going — suggested follow-ups, an open input, or both.

**Why.** Weather questions come in clusters ("do I need an umbrella?" → "when does it stop?" → "what about tomorrow?"). The follow-up chips do two things: they reduce typing on what is often a mobile interaction, and they teach the user the range of questions the agent can actually handle. The persistent input bar keeps the door open for anything the chips didn't anticipate.

**How it shows up in the mockups.**
- Each answer card is followed by 2 context-specific chips ("When does it stop?", "Best outdoor window?") generated from the current answer, not a fixed menu.
- The empty/first-load state uses the same chip pattern as onboarding — starter questions including agentic ones ("What should I wear today?") that hint at capability beyond raw lookup.
- The input bar is always present and its placeholder adapts to context ("Ask a follow-up…" vs "Or type the full city name…").

---

## 6. Ask before guessing — but make asking cheap

<p align="center">
<img width="425" height="300" alt="Location clarification: the agent lists three Springfields with disambiguating state and population context, each resolvable in one tap." src="https://github.com/user-attachments/assets/40f6e145-8d86-4070-adb1-8c9c5e00c6a3" />
</p>

**Principle.** When a query is genuinely ambiguous, the agent asks a clarifying question rather than silently picking. But the clarification is designed to be resolved in a single tap.

**Why.** Silently defaulting (e.g. always choosing the largest city named "Springfield") is fast but occasionally confidently wrong, which erodes trust more than a brief clarifying step. The cost of asking is only justified if asking is nearly frictionless — so the clarification surfaces disambiguating context and resolves on one tap, with a typed override always available.

**How it shows up in the mockups.**
- The ambiguous-location state lists each candidate with the context that disambiguates it (state, population), so the user recognizes the right one instantly.
- Each option is a one-tap button; the input bar still accepts a typed full name for anyone who'd rather not pick from the list.

---

## State inventory

<p align="center">
<img width="420" height="300" alt="Settings view: location, units, and notifications grouped, with segmented controls for unit choices and toggles for on/off preferences." src="https://github.com/user-attachments/assets/d7b00127-6f1c-4623-9f47-7c23d6a93916" />
</p>

The principles above are demonstrated across a deliberately complete set of states, so the design covers the happy path, the agentic edge cases, and the system failure modes:

| State | Primary principle demonstrated |
|---|---|
| Empty / first-load | Continuation path (onboarding via starter chips) |
| Primary query response | Lead with the answer; tie visual to question |
| Multi-day forecast | Lead with the exception; tie visual to question |
| Location clarification | Ask before guessing; make asking cheap |
| Location not found | Never dead-end (user-correctable) |
| Service offline | Never dead-end (system error) |
| Thinking / tool-calling | Make tool calls legible |
| Settings | Logical grouping; right control for each choice type |

---

## Summary

The through-line is that an agentic weather app is a *conversation about a decision*, not a *display of data*. Every principle serves that reframing: lead with the conclusion, show the evidence beneath it, make the live data-fetching visible so the conclusion is trustworthy, and ensure that no state — ambiguous, errored, or empty — ever leaves the user without a next move.


