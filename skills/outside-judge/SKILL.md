---
name: "outside-judge"
description: "Verify a result against something other than the model that made it: find or build an independent check, run it, and report pass, fail or unverified. Use on /outside-judge, 'check this', 'is this right', or before sending work out."
---

# Outside Judge

The model that produced a result doesn't get to grade it. This skill finds a judge that isn't Claude or the user and runs it.

## Steps

1. **List the claims.** Break the result into checkable claims: numbers, facts, conclusions, predictions. Rank them by cost if wrong. A premium, a limit, a coverage gap or a dollar figure in a client email ranks first.
2. **Pick a judge for each top claim**, in this order of preference:
   - **A tool that runs.** Recompute the arithmetic in code, re-run the formula, or re-pull from the source system (your CRM, agency management system, or the original spreadsheet).
   - **The primary source.** The policy form, the dec page, the endorsement, the statute, the carrier's own quote letter. A summary of any of these doesn't count.
   - **Held-out data.** For any pattern or prediction, test it on data that wasn't used to find it, such as an earlier year or another set of locations.
   - **An independent third party.** A public record (assessor, permits, FEMA flood zone), a filed rate, or a reputable outside dataset.
   - **A fresh agent that hasn't seen the work.** Give it the inputs and the question, but not the answer. Use this only when nothing above exists, and say it's the weakest judge.
3. **Run the checks** and record each result: claim | judge | result (**pass / fail / unverified**) | evidence.
4. **Fix or flag.** Correct any failure and re-check it. Anything left unverified gets labeled as unverified in the deliverable itself, not just in chat.

## Output

Give the verdict line first (e.g. "7 pass, 1 fail fixed, 2 unverified"), then the table, then the exact wording changes made to the deliverable.

## Guardrails

- "I reviewed it and it looks right" is not a check. Re-reading your own work doesn't count as judging it.
- Never mark a claim as passing because it sounds plausible. When in doubt, it's unverified.
- A check that can't fail isn't a check. If the judge would pass any answer, find a different judge.
- Coverage claims (what's covered, excluded or sublimited) are checked only against the form language, never against a summary or a proposal.