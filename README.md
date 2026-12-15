# Isolated Decision Board

[![GitHub stars](https://img.shields.io/github/stars/KenLuo888/isolated-decision-board)](https://github.com/KenLuo888/isolated-decision-board) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A decision-quality skill for AI agents: **real** isolated sub-sessions (not one model
role-playing a panel), a structured convergence step, an independent verdict, and a
calibration loop so you can tell whether decisions actually got better.

Built for [OpenClaw](https://openclaw.ai) (`sessions_spawn` / `agents_wait`), with a
documented fallback for tools that cannot spawn isolated sessions.

## What makes it different

- **Isolation is platform-level.** Each perspective runs in its own session with no
  shared history. Most "decision board" prompts ask one model to play 3-7 roles in one
  context - that is a debate performance, not independence.
- **Falsifiable output.** Every verdict must carry 2-4 predictions (event + threshold +
  review date) and a confidence tier, logged in a ledger and scored later.
- **A threshold, not a habit.** Three triggers (money / irreversible / real
  disagreement) plus a false-disagreement check keep the board from becoming ceremony.

## Quick start (OpenClaw)

1. Copy `SKILL.md` into your workspace skills folder (e.g. `~/.openclaw/workspace/skills/isolated-decision-board/SKILL.md`).
2. Ask: "run a decision board on <question>".
3. The skill writes `decisions/<date>-<slug>/` — brief, a/b/c, convergence, verdict,
   and logs predictions in `decisions/LEDGER.md`.

## Other tools

See [docs/ADAPTING.md](docs/ADAPTING.md). Short version: if your tool cannot spawn
isolated sub-sessions, run the **Quick Board** format (same output fields, one page,
one thread) and state that isolation was unavailable.

## Files

```
SKILL.md                 the skill (agentskills.io style frontmatter)
docs/ADAPTING.md         OpenClaw / Claude Code / Cursor / single-context fallback
examples/01-walkthrough.md   composite example of a full board
examples/02-blind-eval.md    how the board was compared against a single-thread answer
templates/               brief, convergence, verdict, ledger
CHANGELOG.md
LICENSE (MIT)
```

## Evidence so far

One internal blind evaluation: same brief, single-thread answer vs board answer,
shuffled X/Y, independent judge. Board 42 / 33. Treat as a single data point, not proof:
the single-thread arm was a first draft and did not get equal effort. The protocol and
fairness caveats are in `examples/02-blind-eval.md`.

## License

MIT
