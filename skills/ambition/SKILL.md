---
name: "ambition"
description: "Run a task through Altitude, Depth and Range in one pass, then send the result to Outside Judge. Use on /ambition, 'make this more ambitious', 'what's the big version of this', or for any task worth more than a quick pass."
---

# Ambition

This skill chains the other four: **altitude**, then **depth**, then **range**, then **outside-judge**. It turns a routine request into the most ambitious version that can still be verified.

## Steps

1. **Triage (one line each).** Say which lenses fit this task:
   - Altitude fits when there's a real outcome and meetings about it. It's weak for creative work.
   - Depth fits when quality matters and raw data or expert methods exist.
   - Range fits when the deliverable has to persuade, decide or withstand an adversary.
   Skip any lens that doesn't fit, and say why.
2. **Altitude.** Follow the altitude skill. Recommend one rung and keep its plumbing-gap list.
3. **Depth**, applied at that rung. Follow the depth skill: four questions, an assumption to test, a stretch target.
4. **Range**, applied at that rung. Follow the range skill: verbs, the crew, the top 3 seats with their methods.
5. **One prompt.** Merge everything into a single rewritten prompt. Lead with the chosen rung, then depth's raw inputs, methods and stretch target, then range's seats, then the outside check.
6. **Get approval.** Show the original task next to the ambitious version, plus the plumbing gaps. Ask: run it, scale it back, or fix the gaps first?
7. **Execute and judge.** Run it with real tools, using parallel subagents for the range seats if available. Then run the outside-judge skill on the result before delivering anything.

## Output, before running

At most one screen: the triage, the chosen rung, the merged prompt, the gaps, and the question.

## Guardrails

- If a lens adds nothing, skip it. Ambition is not the same as length.
- Don't run it before approval. The ambitious version can be expensive, and the user picks the scope.
- Don't deliver without the outside-judge pass.
- If a gap blocks the ambitious version, deliver the best version possible now and name what would unlock the rest.