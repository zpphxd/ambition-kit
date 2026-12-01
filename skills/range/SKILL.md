---
name: range
description: Bring other fields' methods, tools and media to a task: turn its nouns into verbs, assemble the crew the stakes deserve (with an adversary), and run what each field actually does, never role-play. Use on /range, work that must persuade or survive scrutiny, or "who else should look at this".
---

# Range

Look at the work from more fields than used to be economical. The magic comes from bringing in tools and techniques the task would never get by default. The essay's example: using Blender, a 3D modelling and rendering suite, to render interior designs.

## Steps

1. **Turn nouns into verbs.** Rewrite the deliverable as what it actually has to do. A quarterly review isn't "a deck." It's "getting busy people to believe a story about cause and effect, and decide under uncertainty, in 30 minutes." The verbs show which fields matter.
2. **Assemble the crew.** Imagine the stakes are absurd: it must be perfect. List 5–8 fields that bear on the verbs.
   - **Production:** analyst, journalist, editor.
   - **If it's presented:** a motion or audio designer.
   - **At least one adversarial seat:** a short seller, forensic accountant, opposing counsel, red-teamer or plaintiff's attorney.
   - **Then ask:** which field would never be invited to this task, and what would it do? Keep it if the answer is useful.
3. **Give each seat a method, an artifact and its tools.** Name the specific technique the field runs and the concrete thing it produces. Where it helps, also name the field's *tools and media* that the task wouldn't normally use: a 3D render, a simulation, a map, a timeline, a data visualization, an animation, audio, a prototype. Cut any seat that would only contribute opinions.
4. **Run the highest-leverage seats.** In standard work, run 1–2. Run more only in heavy work or when the user asks. Run their actual methods against the same raw inputs, in parallel subagents when available, and install what their tools need. A subagent prompt names the method and its inputs ("pull the 10-K and model the downside case"), never a persona ("you are a short seller").
5. **Merge and report the difference.** Fold the results into the deliverable. Then say, in a line each, what each seat found that a single-field version would have missed.

## Output

The deliverable, improved by the crew's work, then one line for each seat that actually ran: what it produced and what it changed. Seats that were only listed don't appear.

## Example

Task: "Write the pitch for our seed round."
- **Journalist:** finds the one-sentence story and the proof point a reader remembers.
- **Short seller:** researches the bear case using public data, and writes the three questions that kill the deal.
- **Data visualization designer:** builds the one chart that carries the market argument.
- **Motion designer:** turns the core idea into a 30-second animation for the first meeting.

## Guardrails

- **No role-play.** Never "write like a short seller." Always "do what a short seller does to research a position." Role-play makes the transcript weirder without improving the outcome.
- Use the crew to find methods and tools, then run them.
- Add a seat only if its work changes the deliverable.
