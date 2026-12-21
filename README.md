# skills

Version-controlled [Claude Code](https://claude.com/claude-code) skills. Each lives in `<name>/SKILL.md`, mirroring the layout of `~/.claude/skills/`.

Claude Code discovers skills in `~/.claude/skills/`, so the installed skill is a symlink to this repo — edit either path, it's the same file.

## Skills

| skill                | purpose                                                                                    |
| -------------------- | ------------------------------------------------------------------------------------------ |
| `babysit-pr`         | Watch a PR for bot review findings and CI, fix valid ones, repush, re-review the delta.     |
| `codex-computer-use` | Drive a browser or desktop app through Codex, then check its screenshots yourself.          |
| `council`            | Get a read-only review from Claude Opus, GPT Sol, and GPT Astra, fix, and loop until all are satisfied. |
| `delegate`           | Fan independent subtasks out to background subagents, keep working, shepherd them to done.  |
| `ship`               | Stop worktree dev servers, open the PR, babysit to clean, merge only when told to.          |
| `show-me`            | Bring up this worktree's dev env, signed in, and bring back checked screenshots.            |

## Install

```sh
ln -s "$PWD/<name>" ~/.claude/skills/<name>
```

Verify with `head -3 ~/.claude/skills/<name>/SKILL.md`; the skill shows up in Claude Code's skill list on the next session.
