# Personal skills

Personal workflows and experiments for Claude Code and Codex. When a workflow becomes a shared team skill, move it to the team repository and update the local links so there is one copy to maintain.

| Skill | Where to install | Purpose |
| --- | --- | --- |
| `council` | Claude Code and Codex | Request independent reviews from Opus, Sol and Astra. |
| `delegate` | Claude Code and Codex | Assign work by model and verify the combined result. |
| `codex-computer-use` | Claude Code only | Ask the Codex CLI to drive a browser or desktop app. Requires a signed-in Codex CLI. |

## Install

Run from the repository root. These links follow the checked-out branch. If a link already exists, check its destination before replacing it.

```sh
mkdir -p "$HOME/.claude/skills" "$HOME/.codex/skills"
for skill in council delegate; do
  for harness in .claude .codex; do
    target="$HOME/$harness/skills/$skill"
    if [ ! -e "$target" ] && [ ! -L "$target" ]; then
      ln -s "$PWD/$skill" "$target"
    fi
  done
done
target="$HOME/.claude/skills/codex-computer-use"
if [ ! -e "$target" ] && [ ! -L "$target" ]; then
  ln -s "$PWD/codex-computer-use" "$target"
fi
```

Start a new session to pick up the skills.

## Upgrading

Before pulling the cleanup, check for links to `ship`, `show-me`, `babysit-pr` and `gh-rereview-latest-commit` in both skills directories. Repoint those links to your shared checkout or remove the links if you no longer use those skills. Existing links to the removed folders will break.
