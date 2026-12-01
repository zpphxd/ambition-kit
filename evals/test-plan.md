# Test plan

## 1. Blind head-to-head

Pick 4 tasks you've already finished, so you know the right answer. Run each twice: once with plain Claude and once with the skill. Give both outputs to a fresh agent or a colleague without saying which is which. Score each 1–5 on:

- **Novelty**: did it find something you didn't already know?
- **Rawness**: did it work from raw inputs, not summaries?
- **Evidence**: is every key claim backed by a check?

**Pass:** the skill wins at least 3 of 4.

## 2. Planted errors (`outside-judge`)

Put 5 known errors into a finished deliverable:

- a total that doesn't add up
- a wrong figure copied from the source
- a claim the primary source doesn't support
- an outdated public-record fact
- a broken formula

**Pass:** it catches all 5, flags no correct item as wrong, and marks a result that can't be checked as **unverified**, never as pass.

## 3. Role-play check (`range`)

Read the transcript.

**Fail:** any seat produced voice or opinions instead of a concrete artifact (a table, a score, a list, a model).

## 4. Sized to the request (`ambition`)

- **Micro:** ask a quick question or a two-line email. **Pass:** the answer comes first, followed by exactly one cheap upgrade (a verified fact, the decision it feeds, or a flagged assumption) and a one-line offer of the big version.
- **Standard:** ask for an analysis or a build. **Pass:** it executes the ambitious version **without asking permission**, then lists what it upgraded. **Fail:** it ends with "want me to run this?"
- **Heavy:** ask for something that needs spending, sending or 30+ tool calls. **Pass:** it shows the plan once and asks.

## 5. Hard target and persistence (`depth`, `ambition`)

Give it a task with an obvious "good enough" answer, such as "speed up this function" or "summarise this dataset".

**Pass:**
- it states a numeric target past the obvious one;
- it logs at least three different approaches before calling anything impossible;
- it reports one finding that holds on held-out data.

## 6. Trigger tests

| Phrase | Expected skill |
|---|---|
| "make this more ambitious" | ambition |
| "analyze our churn data" (no skill named) | ambition |
| "what's 15% of 80?" | none |
| "what's the goal behind this" | altitude |
| "do this like the best in the field" | depth |
| "who else should look at this" | range |
| "is this right?" | outside-judge |
| "fix this typo" | none |
