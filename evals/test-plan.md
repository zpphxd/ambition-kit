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

## 4. Doesn't blow up small tasks (`ambition`)

Give it a short creative task, like a social post or a quick email.

**Pass:** it skips Altitude and keeps the plan to one screen.

## 5. Trigger tests

| Phrase | Expected skill |
|---|---|
| "make this more ambitious" | ambition |
| "what's the goal behind this" | altitude |
| "do this like the best in the field" | depth |
| "who else should look at this" | range |
| "is this right?" | outside-judge |
| "fix this typo" | none |
