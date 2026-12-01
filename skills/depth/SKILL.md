---
name: depth
description: Do a task the way a field-leading expert would: raw inputs, real instruments, an audacious time-boxed target, a tested assumption, new knowledge where there's data, and an outside check. Use on /depth, high-stakes analysis or code, or "do this like the best".
---

# Depth

Asked to act like a professional, a model often changes its vocabulary without changing its methods. Depth changes the methods. Keep pushing until even the best person in the field could learn something from the result.

## Steps

1. **Answer four questions** before touching the task:
   a. What would a top professional here do that the user didn't ask for?
   b. What is the rawest material they'd start from, instead of the digested version handed over?
   c. Which specific instruments would they use? Name real ones: a database, a statistical model, a simulation, code, a profiler, a test suite. Markdown tables and expert-sounding prose are not instruments.
   d. What, other than Claude or the user, would show the result is right?
2. **Apply four pushes:**
   - **Unreasonable target.** Retrieve the best precedent you can find (a benchmark, the field's best published result, the user's own best past work), then set a goal past it (5 s → 200 ms). Treat it as very reasonable. When it starts to look impossible, it's still solvable: keep trying different approaches until the time box ends, logging each one. Then report the best result reached, what blocked the rest, and the next approach you'd try. Never stop at "impossible."
   - **Attack an assumption.** Name the belief the task rests on, then try to reproduce it from the raw data. Report whether it held.
   - **Produce new knowledge** (when there is data to mine). Once you're deep in the data, find one thing nobody knew: a blind spot, a leading indicator, a hidden cause. Show it holds on data it wasn't found in. If nothing holds up, say so. Never invent a finding.
   - **Outside judge in the loop.** Build the check first. Ideally it's a tool you can run for immediate feedback (a test, a holdout, a recompute against the source), and you iterate against it. Never grade your own work.
3. **Equip yourself.** Pull the raw data. Install what the instruments need. Use connected apps, and name exactly what to pull and from where when you can't reach it.
4. **Execute.** Do the deep version unless it's heavy: a large fan-out, money, irreversible actions or other people's systems. In that case show the plan once and ask.
5. **Deliver.** Give the result, then: the instruments used, the assumption tested and its verdict, the new finding with its out-of-sample evidence, and what the judge said, failures included.

If the user asked for a better *prompt* rather than the work, answer the four questions and return the rewritten prompt that asks for exactly that.

## Example

Task: "Why are customers churning?"
- **Raw input:** event logs and billing records, not the churn dashboard.
- **Instruments:** load the data into a database, then fit a survival model.
- **Assumption attacked:** "Churn is an onboarding problem." Try to reproduce it from cohorts.
- **New knowledge:** simulate last year from the logs, find the earliest churn signal, and show it predicts churn in a held-out quarter.
- **Judge:** prediction accuracy on that held-out quarter.

## Guardrails

- If the method didn't change, the work isn't deeper. Every instrument named in the delivery must actually have been run in this session.
- No outside check means the result is labeled **unverified**. Never present it as proven.
- Depth is not size. One instrument used properly beats five sketched ones.
