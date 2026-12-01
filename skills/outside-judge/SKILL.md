---
name: outside-judge
description: Verify work against something other than the model that made it: find or build an independent check that can fail, run it, and report pass, fail or unverified. Use when an error would cost something (numbers, code, or claims that will be acted on or sent to others), on /outside-judge, or on "is this right?".
---

# Outside Judge

The model that produced a result doesn't get to grade it. Until models can be trusted to judge themselves, insist on an outside check, ideally a tool that runs and gives feedback immediately.

## Steps

1. **List the claims.** Break the work into checkable claims: numbers, facts, conclusions, predictions, and behaviours for code. Rank them by the cost of being wrong. Add one more claim: *this deliverable answers what was actually asked.* Check it by quoting the user's request next to the deliverable's opening. Mark that row **self-check**: it's the weakest test, and it never counts as a pass toward the verdict.
2. **Pick a judge for each high-cost claim**, best first:
   - **Something that runs:** a test suite, recomputing the arithmetic in code, re-pulling from the source system, executing the code, or opening the rendered file.
   - **The primary source:** the contract, statute, filing, spec, dataset or official page. A summary of a source doesn't count.
   - **Held-out data:** for any pattern or prediction, data that wasn't used to find it.
   - **An independent third party:** public records, filed rates, an official registry, a reputable outside dataset.
   - **A fresh agent that hasn't seen the work:** give it the inputs and the question, never the answer. It's the same kind of model, so it's the weakest judge: say so, and never use it for a claim that one of the judges above could check.
3. **Run the checks.** Record each one as: claim | judge | **pass / fail / unverified** | evidence.
4. **Fix and re-check** every failure. Anything still unverified is labeled unverified **in the deliverable itself**, not only in chat.
5. **When used inside other work,** build the judge first and run it during the work, not just at the end.

## Output

Start with a verdict line, e.g. "9 pass, 1 fail fixed, 2 unverified". Count only claims checked by something that ran or was retrieved. Then the table, with the evidence column pointing at the test, query, file or URL, then the exact wording changes made to the deliverable.

## Guardrails

- "I re-read it and it looks right" is not a check.
- A check that can't fail isn't a check. If the judge would pass any answer, find another judge.
- Never mark a claim as passing because it sounds plausible. When in doubt, it's unverified.
- Claims about legal or contract terms are checked against the document's own language, never against a summary of it.
