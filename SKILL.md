---
name: dev-workflow
description: 'Arne''s default pipeline for any code change: isolated git worktree, plan review subagent, grill-me subagent that resolves open questions, implementation subagent, Karpathy-guidelines review, fix subagent, then a PR. Use for "implement", "build", "fix", "add feature", "refactor", or whenever code in a repo is about to change.'
---

# Dev Workflow

Every code change runs through this pipeline. You (the main session) are the **orchestrator**: you set up the worktree, brief each subagent, pass results between them, and open the PR. You do not write the feature code yourself.

```
0. Worktree  →  1. Plan review  →  2. Grill  →  3. Implement  →  4. Review  →  5. Fix  →  6. PR  →  7. Cleanup
   (you)          (Plan agent)     (subagent)    (subagent)      (subagent)    (subagent)   (you)
```

Run the steps strictly in order; each step's output is the next step's input. Give a one-line status update to the user after each step.

**Skill split:** ponytail decides *what* gets built (steps 1–3); Karpathy guards *how* it's changed and checked (steps 3–5). The ponytail plugin's hooks already inject it into every subagent, so the briefs only name it where a step leans on it. The review deliberately uses Karpathy, not `ponytail-review`, so the implementer isn't reviewed by its own rulebook.

## 0. Set up the worktree (orchestrator)

From the repo the user is working in:

```bash
REPO=$(git rev-parse --show-toplevel)
NAME=$(basename "$REPO")
git -C "$REPO" symbolic-ref -q refs/remotes/origin/HEAD >/dev/null || git -C "$REPO" remote set-head origin --auto
BASE=$(git -C "$REPO" symbolic-ref --short refs/remotes/origin/HEAD | sed 's#^origin/##')   # e.g. main
# If the repo's CLAUDE.md names a different integration branch (e.g. develop/staging), use that as BASE instead.
SLUG=<short-kebab-task-name>
BRANCH=feat/$SLUG            # fix/…, chore/… as fits
WT_ROOT=$(dirname "$REPO")/.worktrees/$NAME
WT=$WT_ROOT/$SLUG
PLAN=$WT_ROOT/$SLUG.plan.md   # lives outside the repo, never committed

git -C "$REPO" fetch origin
git -C "$REPO" worktree add -b "$BRANCH" "$WT" "origin/$BASE"
```

Then make the worktree runnable:
- Copy untracked env files the project needs (`.env`, `.env.local`, … — whatever exists in `$REPO` and is gitignored) into `$WT`.
- Install dependencies in `$WT` with the project's package manager (respect `.nvmrc`/`engines`, lockfile).
- Read the repo's `CLAUDE.md` / README for build, test, lint commands. Note them; every subagent gets them.

Never work in the main checkout and never commit to the default branch.

**Every subagent brief must include:** the absolute `$WT` path ("work only inside this directory; use absolute paths or `git -C $WT`"), the `$PLAN` path, the base branch, and the build/test/lint commands.

## 1. Plan review — `Plan` subagent

If the user already has a plan (plan mode, pasted, a ticket), write it to `$PLAN`. Otherwise write a first draft from the request yourself.

Launch an `Agent` with `subagent_type: "Plan"`:
> Review and improve the implementation plan at `$PLAN` for the codebase at `$WT`. Read the code it touches and the code it should touch but doesn't. Check names, signatures, callers and existing patterns against the real code. Load the skill `ponytail:ponytail` and run each planned change through its ladder (needed at all? already in this codebase? stdlib/platform? installed dependency?); name the existing helper, pattern or dependency each step reuses, and cut steps nobody asked for. Return the full revised plan in markdown: goal, success criteria (how we'll verify it works), step-by-step changes with file paths, risks, and a list of open questions. Don't implement anything.

The Plan agent is read-only — write its returned plan to `$PLAN` yourself.

## 2. Grill the plan — general-purpose subagent

Launch an `Agent` (general-purpose):
> Load the skill `overfly-skills:grill-me` via the Skill tool and apply it to the plan at `$PLAN` (codebase at `$WT`, use its code-rigour section).
> Also apply `ponytail:ponytail` at its **ultra** level: besides "how does this break?", ask of every step "does the need justify this?" and cut or shrink what it doesn't.
> **You are running autonomously: do not call AskUserQuestion.** Play both sides: for every question grill-me would ask, investigate the code and answer it yourself with the option you'd recommend and a one-line reason. Resolve every open question in the plan the same way.
> Then rewrite `$PLAN` in place with all decisions folded in, and append a `## Decisions` section (question → answer → reason).
> Only if a question genuinely can't be answered from the code or common sense (business intent, product preference, credentials, irreversible external effects), list it under `## Escalations` instead of guessing.
> Reply with: the decisions list and the escalations list.

If there are escalations: ask the user with `AskUserQuestion` (recommended option first), write their answers into `$PLAN`, then continue. No escalations → continue without stopping.

## 3. Implement — general-purpose subagent

Launch an `Agent` (general-purpose):
> Implement the plan at `$PLAN` in the worktree `$WT` (branch `$BRANCH`). Follow the plan; if reality forces a deviation, make the smallest sensible one and note it. Follow `ponytail:ponytail` (full level) for the code itself: reuse before writing, smallest complete diff, every caller covered. Also load `overfly-skills:karpathy-coding-guidelines` and keep to its Surgical Changes rule: match the surrounding code style, don't touch adjacent code, every changed line traces to the plan. Verify against the plan's success criteria by actually running things (tests, typecheck, lint, the app/script where relevant). Commit in logical commits on `$BRANCH` (don't push). Reply with: what changed (files), deviations from the plan, verification commands and their results, anything left unverified.

## 4. Review — general-purpose subagent

Launch an `Agent` (general-purpose), fresh context, review only:
> Load the skill `overfly-skills:karpathy-coding-guidelines` via the Skill tool. Review the diff `git -C $WT diff origin/$BASE...HEAD` against those guidelines and against the plan at `$PLAN`. Look for: overcomplication and speculative code, changes not traceable to the plan, unrelated edits, unstated assumptions, missing or fake verification, bugs, and code that reimplements an existing helper, the stdlib or an installed dependency. **Do not edit files.** Reply with a numbered findings list, each with `file:line`, severity (must-fix / should-fix / nit), the problem, and the concrete fix. Say "no findings" if clean.

## 5. Fix — general-purpose subagent

Skip if the review had no must-fix or should-fix findings.

Launch an `Agent` (general-purpose):
> In worktree `$WT` (branch `$BRANCH`), apply these review findings: <paste findings>. Fix all must-fix and should-fix items; fix nits only if trivial. If you disagree with a finding, skip it and say why. Keep to Karpathy's Surgical Changes rule: change only what the findings require, nothing adjacent. Re-run the verification (tests, typecheck, lint). Commit the fixes. Reply with: per finding fixed/skipped (+ reason), and verification results.

If must-fix items were skipped or verification fails, run one more review (step 4) → fix (step 5) round. After that, stop looping and report what's still open in the PR.

## 6. Open the PR (orchestrator)

Push the branch and open the PR yourself, without asking first and without handing Arne a `!` command. Only if auto-mode blocks the push or the PR call, say so and hand over the exact command. Arne merges: never merge a PR yourself unless he names it explicitly ("merge 12"). Repo settings, rulesets and branch deletion on GitHub also stay with him.

```bash
git -C "$WT" push -u origin "$BRANCH"
gh pr create --repo <owner/repo> --head "$BRANCH" --base "$BASE" --title "<title>" --body-file <file>
```

PR body (write to a file in your scratchpad):
- **Summary** — what and why, 2–4 bullets
- **Key decisions** — from the plan's `## Decisions` (only the ones a reviewer should know)
- **Review** — Karpathy review findings and how each was handled (fixed / skipped + reason)
- **Verification** — commands run and results; anything not verified, stated plainly
- **Open points** — deviations, follow-ups
- the attribution line from the system reminder

Then tell the user: PR link, a 3-line summary, and that the worktree stays at `$WT` until the PR is merged.

## 7. Clean up after merge (orchestrator)

As soon as the PR is merged (by Arne, or by you on his explicit "merge N"), remove the worktree and the local branch, without asking:

```bash
git -C "$REPO" fetch --prune origin
git -C "$REPO" merge-base --is-ancestor "$BRANCH" "origin/$BASE"   # must succeed, otherwise stop
git -C "$REPO" worktree remove "$WT"     # no --force; if it refuses (uncommitted or untracked files), stop and report
git -C "$REPO" branch -D "$BRANCH"       # safe after the ancestor check; -d fails when the main checkout sits on another branch
rm -f "$PLAN"                            # only if nothing else references it
```

- Before removing, stop any local server running from that worktree (e.g. `lsof -ti tcp:3000 | xargs kill`), and delete secret files you created there (e.g. `.env.local`).
- Only clean up worktrees that this session created. Leave worktrees from other sessions or for unmerged work alone, even under the same `.worktrees/` folder.
- Deleting the remote branch on GitHub stays with Arne (or the repo's "delete branch on merge" setting).

## Rules

- Report outcomes honestly: failing tests, skipped findings, unverified parts go into the PR body, not under the rug.
- If a subagent's result is missing something its brief asked for, send it back via `SendMessage` rather than filling the gap yourself.
- If the user says "quick fix, skip the workflow" (or similar), do what they say for that task.
