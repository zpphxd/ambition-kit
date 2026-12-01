# Ambition Kit

**Five Claude skills that make AI do bigger work, not just faster work.**

Most people use AI for speed: the same task, done quicker. Ambition Kit adds the other three kinds of ambition, plus a check that keeps the bigger result honest.

```
You:    "Make the QBR deck."
Plain:  A deck with this quarter's numbers.
/ambition:
  Altitude → What's the deck for? Catching problems early and moving money.
             Build the system that does that, tested on last year.
  Depth    → Start from raw data, not summaries. Test the belief that
             churn is an onboarding problem. Find the earliest signal.
  Range    → Bring in a forensic accountant and a short seller, running
             their actual methods. No role-play.
  Judge    → Check every number against code, sources or held-out data
             before it ships.
```

---

## The five skills

| Skill | What it does | Use it when… |
|---|---|---|
| **`/ambition`** | The default upgrade. Delivers what you asked for, plus the most ambitious version that can be verified: a hard target, the rung above, expert methods, other fields' tools, and an outside check. Sized to the request. | Any substantive task. **Start here.** |
| **`/altitude`** | Finds the goal beyond the goal (output → decisions → system), delivers the rung above what you asked, and builds the durable workflow that takes you out of the loop. | Recurring work, or anything that ends in a meeting. |
| **`/depth`** | Does the task the way a field-leading expert would: raw inputs, real instruments, an unreasonable target pursued until it's met, a tested assumption, one new finding proven on unseen data. | Money, liability or quality is on the line. |
| **`/range`** | Recasts the deliverable's nouns as verbs and assembles a cross-field crew with an adversary. Each seat runs its field's real methods, tools and media. No role-play. | The output has to persuade someone or survive scrutiny. |
| **`/outside-judge`** | Checks every important claim against something other than the model that made it: code, primary sources, held-out data, third parties. Reports pass, fail or unverified. | Before anything goes out the door. |

---

## Install

**Claude app (desktop or web)**
1. Download [`dist/ambition-kit.plugin`](dist/ambition-kit.plugin) (click **Download raw file**).
2. Open it in Claude and press **Install**.

**Claude Code**
```bash
git clone https://github.com/zpphxd/ambition-kit
/plugin install ./ambition-kit
```

**Just one skill?** Copy any folder under `skills/` into `~/.claude/skills/`.

---

## Use it

You don't need a slash command. Each skill triggers on everyday phrasing:

| Say something like… | Loads |
|---|---|
| Any substantive request, or "make this more ambitious" · "what's the big version" | `ambition` |
| "what's the goal behind this" · "stop me doing this by hand" | `altitude` |
| "do this like the best in the field" · "go deeper" | `depth` |
| "who else should look at this" · "poke holes from other angles" | `range` |
| "is this right?" · "check this before I send it" | `outside-judge` |

### Real prompts to try

- `/ambition Build my renewal proposal for this account` → becomes a renewal-readiness system that would have caught last year's surprises.
- `/depth Summarize these loss runs` → claim-level data, frequency and severity by cause, a tested assumption, and a check against held-out years.
- `/range Write the pitch for our seed round` → a skeptical VC, a market analyst and a regulatory lawyer each run their real method on it.
- `/outside-judge` on any spreadsheet, memo or proposal you're about to send.

More examples, work and everyday, are in [`examples/everyday.md`](examples/everyday.md). They cover dinner plans, gifts, training plans, trips and negotiations.

---

## How it works

```
             ┌─────────────┐
 your task → │  /ambition  │  triage: which lenses fit?
             └──────┬──────┘
        ┌───────────┼───────────┐
        ▼           ▼           ▼
   /altitude     /depth      /range
   (outcome)  (expert method) (other fields)
        └───────────┼───────────┘
                    ▼
      set a hard target · equip (install/connect)
                    ▼
        run with the judge in the loop
                    ▼
             /outside-judge  → pass / fail / unverified
                    ▼
                 deliver
```

**Design rules baked in:**
- **Depth, not size.** If the method didn't change, it isn't deeper.
- **No role-play.** Range never says "write like X". It says "do what X does."
- **No self-grading.** Outside Judge always uses an external check, or labels the result unverified.
- **Sized to the request.** A small ask gets the answer plus one free upgrade. Standard work runs ambitious without stopping. Heavy, costly or irreversible work shows the plan once and asks.
- **Specific, hard targets.** Every run sets a number or a test to hit, finds the best precedent and aims past it, and tries three approaches before calling anything impossible.
- **Equip, don't excuse.** Claude installs, connects and builds the plumbing the ambitious version needs, and names only what truly needs you.

---

## Testing

[`evals/test-plan.md`](evals/test-plan.md) covers six tests, and [`evals/article-coverage.md`](evals/article-coverage.md) maps every technique in the source essay to the skill step that carries it out:

1. Blind head-to-head on work you've already finished.
2. Planted errors for Outside Judge.
3. A role-play check for Range.
4. Sizing: small asks get one free upgrade, standard work runs without permission-asking, heavy work asks once.
5. Hard targets and persistence.
6. Trigger phrases.

If the skill doesn't win at least 3 of the 4 head-to-heads, it isn't adding anything.

---

## Repo layout

```
ambition-kit/
├── .claude-plugin/plugin.json
├── skills/
│   ├── ambition/SKILL.md
│   ├── altitude/SKILL.md
│   ├── depth/SKILL.md
│   ├── range/SKILL.md
│   └── outside-judge/SKILL.md
├── examples/everyday.md
├── evals/test-plan.md
└── LICENSE
```

---

## Credit

The Speed / Altitude / Depth / Range framework comes from Felix Rieseberg's essay **"How to be more ambitious: A tutorial for humans with models"** (October 13, 2026). Read the original. Ambition Kit turns its advice into workflows Claude can run, and [`evals/article-coverage.md`](evals/article-coverage.md) maps each of its techniques to the skill step that carries it out.

This is an independent project. It isn't affiliated with or endorsed by Anthropic.

Built by [Zach Powers](https://github.com/zpphxd). Pull requests welcome, especially new examples and eval cases from your own field.

## License

MIT
