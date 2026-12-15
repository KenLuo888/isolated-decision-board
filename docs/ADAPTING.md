# Adapting to other tools

The skill's quality claim rests on **isolated sub-sessions**: separate contexts that
never see each other's output or the moderator's opinions.

| Tool | Isolation | What to do |
|---|---|---|
| OpenClaw | Yes — `sessions_spawn` (isolated), `agents_wait` | Run Full Board as written |
| Claude Code / Codex CLI | Depends on subagent support | If subagents have clean context, use them; otherwise Quick Board |
| Cursor | Limited | Quick Board, or sequential prompts with explicit "do not assume other answers" |
| Chat-only (ChatGPT, Claude web) | No | Quick Board, one message per role, and **state** that isolation was not available |

Never claim a Full Board ran when the perspectives shared a context. The skill requires
the output to disclose the isolation level:

```
isolation: full (3 isolated sub-sessions) | partial (sequential, same context) | none (quick board)
```

## Cost

Per Full Board: 3 diverging sessions + at most 1 devil's advocate + 1 judge where used.
Keep each session to one round. Do not use for routine execution.

## Data hygiene

The brief and outputs often contain business-sensitive material. Keep `decisions/` out
of public repos; the `templates/` here are generic.
