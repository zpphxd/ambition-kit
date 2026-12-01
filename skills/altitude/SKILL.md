---
name: altitude
description: Work at the outcome behind a task, not the task. Find the goal beyond the goal, deliver the rung above what was asked, and build the durable workflow that takes the user out of the loop. Use on /altitude, recurring work, or "what's the goal behind this".
---

# Altitude

A request is the user's best guess at how to get an outcome. Altitude finds the outcome and works at that level. The article's own example: stop asking Claude to fix crashes one at a time, and ask it to keep the app crash-free.

## Steps

1. **State the task** as given, in one line.
2. **Ask what should happen next.** What will the user do with this output? Who acts on it, and what do they decide?
3. **Climb the rungs.** Use only data you actually pulled. A rung argued from memory doesn't count. Get each one by asking "and then what has to happen?"
   - **Rung 1: the output, with full context.** Gather every bit of data that explains the situation, not just the template fields. Answer what changed, why, and what to do about it.
   - **Rung 2: the decisions it feeds.** Name the most urgent 2–3 decisions. Draft options with arguments for and against, and give a recommendation.
   - **Rung 3: the system it serves.** Name the job the recurring artifact or meeting exists to do. Design a better way to do that job. Show from the user's own history that it would have caught things sooner. Then **run it alongside the current process**: one shadow run on current data now, plus a scheduled run for the next cycle, so the two can be compared.
4. **Check the fit.**
   - A strong sign that altitude fits: people hold meetings about this work.
   - The essay says altitude works less well for creative work, so ease off there. At most, keep the audience's intended reaction in mind, and spend the effort on Depth or Range instead.
   - Stop at the highest rung with a checkable outcome. "Go make money" is too high.
5. **Build the plumbing.** For the chosen rung, list what Claude needs to run it without being fed task after task: data sources, connected apps, history, mappings, and a place to verify results.
   - Build what's cheap: a fetch script, a lookup table, a scheduled task.
   - Mark the rest **missing**, along with who can grant it.
6. **Deliver up a rung.**
   - Hand over what was asked plus the next rung up.
   - For recurring work, set up the durable workflow, or propose it when it needs access you don't have.
   - Ask first only when the higher rung is expensive, irreversible or outside your access.

## Output

1. The deliverable.
2. The rung above it.
3. The workflow: built, or proposed with its plumbing gaps.

Keep the rung reasoning to a few lines. The work carries the argument.

## Example

Task: "Build the quarterly business review deck."
- **Rung 1:** the deck, built from all available data, answering what changed this quarter, why, and what to do about it.
- **Rung 2:** the three most urgent decisions it should drive, each with arguments for and against.
- **Rung 3:** the review exists so leadership catches problems early and moves money and people. Design a standing monitor that does that, back-test it on last year to show it would have caught issues sooner, and run it beside the deck for one quarter.

## Guardrails

- Never fake a rung you lack the access to reach. Name the gap.
- Three sharp rungs beat five vague ones.
- The higher rung is added to the asked-for deliverable. It never replaces it.
