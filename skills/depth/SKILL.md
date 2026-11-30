---
name: "depth"
description: "Make a task deeper, not bigger: rewrite it the way a field-leading expert would, with raw inputs, expert tools, tested assumptions and an outside check. Use on /depth or 'do this like the best in the field'."
---

# Depth

The goal is to do the task the way the best person in the field would, and to keep going until even that person could learn something from it.

## Steps

1. **Answer four questions** before touching the task:
   a. What would a top professional in this field do here that the user didn't ask for?
   b. What is the rawest material they would start from, instead of the pre-digested version the user handed over?
   c. Which specific methods and tools would they use? Name real ones: a database, a statistical model, a simulation, code. A markdown table is not one of them.
   d. What, other than Claude or the user, would show the result is right? Examples: a test, a held-out dataset, a carrier's rating output, a third-party source.
2. **Add two pushes.**
   - **An assumption to attack.** Name the belief the task quietly rests on. Turn it into something to reproduce, or fail to reproduce, from the raw data.
   - **A stretch target.** Set a goal well past what was asked and treat it as solvable. If it starts to look impossible, keep going before you conclude it is.
3. **Rewrite the prompt** so it asks for exactly that, and show the rewrite.
4. **Run it on approval.** Build the outside check first. Run the work with real tools. Report what the check said, failures included.

## Output

Give the four answers, then the two pushes, then the rewritten prompt, then the question "run it?"

## Example (commercial insurance)

Task: "Summarize this account's loss runs."
- Raw input: 5–10 years of claim-level carrier loss runs, not the summary page.
- Method: load the claims into a table, break out frequency and severity by cause and location, and apply loss development and trend.
- Assumption to attack: "Losses are water damage from old buildings." Test it against construction year and cause codes.
- New knowledge: find the earliest leading indicator of a large loss, then show it predicts on held-out years.
- Outside check: compare against the carrier's own loss pick or experience rating.

## Guardrails

- New vocabulary is not depth. If the method didn't change, the work isn't deeper.
- Never grade your own work. If there's no outside check, build one or label the result unverified.
- If the raw material is out of reach, name exactly what to pull and from where.