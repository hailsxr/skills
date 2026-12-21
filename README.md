# skills

Version-controlled skills for [Claude Code](https://claude.com/claude-code) and Codex. Each lives in `<name>/SKILL.md`.

Installed skills are symlinks into this repo, so editing either path edits the same file. They follow whatever branch is checked out.

## Skills

| skill                       | purpose                                                                                    |
| --------------------------- | ------------------------------------------------------------------------------------------ |
| `babysit-pr`                | Watch a PR for bot review findings and CI, fix valid ones, repush, re-review the delta.    |
| `codex-computer-use`        | Drive a browser or desktop app through Codex, then check its screenshots yourself.         |
| `council`                   | Request independent reviews from Opus, Sol, and Astra. Apply fixes when requested.         |
| `delegate`                  | Assign work by model and verify the combined result when delegation is requested.          |
| `gh-rereview-latest-commit` | Ask Codex to re-review only a PR's latest commit.                                          |
| `ship`                      | Stop worktree dev servers, open the PR, babysit to clean, merge only when told to.         |
| `show-me`                   | Bring up this worktree's dev env, signed in, and bring back checked screenshots.           |

## Install

```sh
ln -s "$PWD/<name>" ~/.claude/skills/<name>
ln -s "$PWD/<name>" ~/.codex/skills/<name>
```

Verify with `head -3 ~/.claude/skills/<name>/SKILL.md`. The skill shows up on the next session.
