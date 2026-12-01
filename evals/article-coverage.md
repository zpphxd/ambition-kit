# Essay coverage

Every technique in the source essay, mapped to the skill step that carries it out. A blind reviewer (a fresh agent that hadn't seen the drafting) audited the first rewrite against the essay. Its findings are fixed below; "Fixed after review" marks those.

| Essay technique | Skill and step | Status |
|---|---|---|
| Speed is the baseline, not the ambition | ambition intro, and "deliver what was asked first" | Implemented |
| "What's the goal beyond the goal?" | altitude 2–3; ambition 2 | Implemented |
| QBR ladder: all the data → urgent decisions with for/against → redesign the mechanism, prove it on history | altitude 3, rungs 1–3 | Implemented |
| "Run it beside the current one for a quarter" | altitude rung 3: a shadow run now plus a scheduled run next cycle | Fixed after review |
| Meetings are the tell; altitude suits creative work less | altitude 4 eases off for creative work; ambition 2 does the same | Fixed after review |
| Durable workflows that take the human out of the loop; change the workflow and plumbing | altitude 5–6; ambition 3 | Implemented |
| Models switch vocabulary, not methods: insist on real instruments | depth 1c, plus the guardrail that every named instrument must actually run | Implemented |
| Unreasonable goals, "it's very reasonable, keep going" | depth push 1; ambition 1. There's no "impossible" exit: report the best result and the next approach | Fixed after review |
| Challenge what you know against raw data | depth push 2 | Implemented |
| Produce new knowledge, validated on unseen data | depth push 3, only when there is data to mine, never invented | Fixed after review |
| Outside judge, ideally a tool that runs | outside-judge; ambition 4 (judge built first, kept in the loop) | Implemented |
| The four-question depth prompt | depth 1, plus the prompt-rewrite clause | Implemented |
| Nouns into verbs | range 1 | Implemented |
| Assemble the crew: analyst, journalist, editor, motion and audio designer, short seller, forensic accountant | range 2 | Implemented |
| Other fields' tools and media (the Blender example) | range 3; ambition 2 | Implemented |
| "Don't ask it to write like a short seller; do what a short seller does" | range guardrail; subagent prompts name a method, never a persona | Fixed after review |
| Multi-agent work makes range economical | range 4: parallel subagents, budgeted by size | Implemented |
| Computer, installable software, data access and connectors | ambition 3; depth 3 | Implemented |
| Specific hard goals beat "do your best" | ambition 1 | Implemented |
| Audacious goals **with tight deadlines** | ambition 1: time box in tool calls or minutes | Fixed after review |
| Doing it after watching someone else do it | ambition 1 and depth push 1: the precedent must be retrieved, not recalled | Fixed after review |
| Permission to fail | ambition 5: report a stretch attempt that fell short, with evidence | Implemented |

## Behaviour fixes from the review

- **Tiers no longer contradict.** Standard work runs one axis, plus a second only if it's cheap, capped at about 30 tool calls.
- **Proof of work.** Every "upgrade" bullet must point to something that ran or was retrieved this session.
- **No micro-tier upsell.** The bigger version is mentioned only when it would change the user's decision.
- **Triggering.** Ambition loads alongside domain skills for any request that produces work, and skips chit-chat, single facts and one-line rewrites. Outside Judge triggers only when an error would cost something.
- **Less drift.** Ambition no longer restates the other skills; it points to them.
