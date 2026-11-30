---
name: "altitude"
description: "Climb a task to the outcome behind it: three higher-level framings, a check of what access is missing, then build the one that stops the user feeding tasks. Use on /altitude or 'what's the goal behind this'."
---

# Altitude

The task the user gives is their best guess at how to get an outcome. This skill finds the outcome and works at that level instead.

## Steps

1. **Restate the task** as given, in one line.
2. **Climb three rungs.** Get each one by asking "and then what has to happen?"
   - **Rung 1: the output, with full context.** Don't just fill in the template fields. Pull every piece of data that explains the business and answer what changed, why, and what to do about it.
   - **Rung 2: the decisions it feeds.** Name the 3 most urgent decisions this output exists to drive. Draft options with arguments for and against each.
   - **Rung 3: the system it serves.** Name the job the recurring artifact or meeting does. Design a better way to do that job. Back-test it against the user's own history to show it would have caught things sooner. Propose running it alongside the current process for one cycle.
3. **Check the fit.** Altitude works when there's a real outcome and people hold meetings about it. It works poorly for creative work. If the fit is weak, say so and stop at Rung 1.
4. **Check the plumbing.** For the chosen rung, list what Claude needs to run it without being fed tasks: data sources, connectors, credentials, history, and a way to verify results. Mark each item **have** or **missing**.
5. **Pick and run.** Recommend a rung, then ask which one to run. If it's Rung 3, offer to set it up as a scheduled task once it works.

## Output

Be compact. Give the task, then the three rungs (one line each, plus what each would take), then the plumbing gaps, then the recommendation.

## Example (commercial insurance)

Task: "Build the renewal proposal for Account X."
- Rung 1: the proposal, plus a narrative of what changed in the risk and the market, built from full loss history, SOV changes and marketing results.
- Rung 2: the client's real decisions (retain or move, limit adequacy, deductible buy-down), each with for and against.
- Rung 3: "No client is surprised at renewal." A standing renewal-readiness monitor across the book, starting 120 days out. Back-test it on last year's renewals to show which surprises it would have flagged.

## Guardrails

- Stop at the highest rung that has a checkable outcome. "Go make money" is too high.
- If a rung needs access you don't have, name the gap. Don't fake the rung.
- Don't pad. Three sharp rungs beat five vague ones.