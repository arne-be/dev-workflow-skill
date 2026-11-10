# dev-workflow

A Claude Code skill: every code change runs through worktree → plan review → grill → implement → Karpathy review → fix → PR.

## Install

```bash
git clone https://github.com/arne-be/dev-workflow-skill ~/.claude/skills/dev-workflow
```

Needs the `overfly-skills` plugin (for `grill-me` and `karpathy-coding-guidelines`) and the `ponytail` plugin.
Update with `git -C ~/.claude/skills/dev-workflow pull`.
