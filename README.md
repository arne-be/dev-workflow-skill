# dev-workflow

A Claude Code skill: every code change runs through worktree → plan review → grill → implement → draft PR → code review (Matt Pocock + bug check) on the PR ⇄ fix (max 3 rounds).

## Install

```bash
git clone https://github.com/arne-be/dev-workflow-skill ~/.claude/skills/dev-workflow
```

Needs the `overfly-skills` plugin (for `grill-me` and `karpathy-coding-guidelines`), the `mattpocock-skills` plugin (for `code-review`) and the `ponytail` plugin.
Update with `git -C ~/.claude/skills/dev-workflow pull`.

Link the per-step agent files, which pin each step's model, into your user agents folder, then start a new session:

```bash
mkdir -p ~/.claude/agents && ln -sf ~/.claude/skills/dev-workflow/agents/*.md ~/.claude/agents/
```
