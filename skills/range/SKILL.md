---
name: "range"
description: "Widen a task across fields: recast its nouns as verbs, assemble the cross-field crew that would nail it, and run each field's real methods, not role-play. Use on /range or 'who else should look at this'."
---

# Range

Look at the work through more fields than used to be economical, and borrow each field's actual techniques.

## Steps

1. **Turn nouns into verbs.** Rewrite the deliverable as what it actually has to do. For example, "a renewal proposal" becomes "getting a CFO to trust a price increase and choose a structure in 20 minutes."
2. **Assemble the crew.** Imagine the stakes are absurdly high. List 5–8 fields whose methods bear on those verbs. Include at least one adversarial seat, such as a short seller, forensic accountant, plaintiff's attorney, claims adjuster or opposing counsel.
3. **Give each seat a method.** For every field, name the specific technique it would run and the concrete artifact that technique produces. Cut any seat that would only contribute opinions.
4. **Run the top 3.** Pick the three seats with the most leverage. Run each against the same raw inputs, in parallel subagents if available, then merge the results.
5. **Report the delta.** Say what each seat found that a single-field version would have missed.

## Output

Give the verb restatement, then the crew table (field | technique | artifact), then the 3 chosen seats, then the findings and the delta.

## Example (commercial insurance)

Task: place a 1920s Chicago courtyard building.
- Structural engineer: roof and masonry load path against construction age. Artifact: a list of deficiencies to get ahead of at inspection.
- Plaintiff's attorney: premises-liability exposure and venue severity. Artifact: the claim scenario most likely to blow through the limits, and the limit it implies.
- Data scientist: geospatial crime and claims overlay. Artifact: a building score against nearby comparable buildings.
- Short seller, aimed at the owner: leverage, deferred maintenance, distress signals. Artifact: the reasons this account goes bad.

## Guardrails

- No role-play. Never "write like X"; always "do what X does to research this."
- Role-play makes the transcript weirder without improving the result. If a seat's output is just voice, delete the seat.
- Use the crew to find methods, then run those methods.