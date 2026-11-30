# Ambition Kit

**Five Claude skills for using AI more ambitiously, not just faster.**

Most people use AI for *speed*: the same task, done quicker. This kit covers the other three kinds of ambition, and adds a check so the bigger result is still right.

| Skill | What it does | Reach for it when… |
|---|---|---|
| `/ambition` | Runs Altitude, Depth and Range in order, then Outside Judge. Skips any lens that doesn't fit. | Any task worth more than a quick pass. **Start here.** |
| `/altitude` | Turns the task into the outcome behind it: the output, the decisions it feeds, the system it serves. | You keep making the same kind of request. |
| `/depth` | Rewrites the task the way a top expert would do it: raw inputs, real methods, a tested assumption, a stretch target. | Money, liability or quality is on the line. |
| `/range` | Recasts the deliverable as verbs and assembles a cross-field crew, each seat running a real method (no role-play). | The output has to persuade someone or survive an adversary. |
| `/outside-judge` | Checks claims against something other than the model: code, primary sources, held-out data, third parties. | Before anything goes out the door. |

## Install

**Claude (desktop or web):** download `ambition-kit.plugin` from Releases and open it, or upload the folder as a plugin.

**Claude Code:**
```bash
/plugin install <path-or-git-url-to-this-repo>
```

Or copy any folder under `skills/` into `~/.claude/skills/` to use a single skill on its own.

## Routing

You don't need to type a slash command. Each skill's description includes the phrases that trigger it:

- "make this more ambitious" / "what's the big version" → **ambition**
- "what's the goal behind this" → **altitude**
- "do this like the best in the field" → **depth**
- "who else should look at this" → **range**
- "is this right?" / "check this" → **outside-judge**

## Examples

- Work examples (commercial insurance) are inside each `SKILL.md`.
- Everyday examples (dinner, gifts, training, trips, negotiations) are in [`examples/everyday.md`](examples/everyday.md).

## Testing

See [`evals/test-plan.md`](evals/test-plan.md) for the tests I use: blind head-to-head runs, planted errors, a role-play check, a check that it doesn't blow up small tasks, and trigger tests.

## Credit

The Speed / Altitude / Depth / Range framework comes from **[ESSAY TITLE — LINK]**. These skills turn its advice into workflows Claude can run.

## License

MIT
