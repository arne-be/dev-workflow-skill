---
name: dev-workflow
description: 'Arne''s default pipeline for any code change: isolated git worktree, plan review subagent, grill-me subagent that resolves open questions, implementation subagent, draft PR, then a loop of Matt Pocock code review (Standards + Spec) plus a bug check and a fix subagent (max 3 rounds; only the last review is posted on the PR). Use for "implement", "build", "fix", "add feature", "refactor", or whenever code in a repo is about to change.'
---

# Dev Workflow

Every code change runs through this pipeline. You (the main session) are the **orchestrator**: you set up the worktree, brief each subagent, pass results between them, and open the PR. You do not write the feature code yourself.

```
0. Worktree  →  1. Plan review  →  2. Grill  →  3. Implement  →  4. Draft PR  →  5. Review ⇄ Fix  →  6. Finish PR  →  7. Cleanup  →  8. Learn
   (you)          (dev-plan)       (dev-grill)   (dev-implement)      (you)          (subagents, ≤3×)    (you)            (you)         (you)
```

Run the steps strictly in order; each step's output is the next step's input. Give a one-line status update to the user after each step.

**Impact level** (Docs-only / Low / Medium / High, step 1) decides how much of the pipeline runs, so small changes stay cheap and risky ones get a human checkpoint. Classify explicitly, say the level in the status update with a one-line reason, and record it in the PR body. **When in doubt, take the higher level. Move up mid-task, never down.**

**Skill split:** ponytail decides *what* gets built (steps 1–3); Karpathy guards *how* it's changed (steps 3 and 5c); Matt Pocock's `code-review` plus a Correctness axis checks it (step 5a). The ponytail plugin's hooks already inject it into every subagent, so the briefs only name it where a step leans on it. The review deliberately uses neither ponytail nor Karpathy, so the implementer isn't reviewed by its own rulebook.

## Agent types (one per step)

Each subagent step has its own agent type. Its file in `agents/` (linked into `~/.claude/agents/`) sets which model runs it, so changing a step's model is one frontmatter line there.

| Step | `subagent_type` |
|---|---|
| 1 Plan review | `dev-plan` |
| 2 Grill | `dev-grill` |
| 3 Implement, 5c Fix: Medium and High | `dev-implement` |
| 3 Implement, 5c Fix: Low | `dev-implement-low` |
| 5a Review sub-agents (Standards, Spec, Correctness) | `dev-review` |

- **Never pass `model` on an `Agent` call.** A per-call model overrides the agent file.
- Pick the type by the impact level at the moment you spawn. After a move up from Low, spawn a fresh `dev-implement`; don't continue the `dev-implement-low` agent via `SendMessage`.
- If a `dev-*` type is "not found", stop and tell Arne (the links in `~/.claude/agents/` are missing, or the session predates them). Don't fall back to another type.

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
REVIEWS=$WT_ROOT/$SLUG.reviews   # per-round review + fix reports (step 5), outside the repo; mkdir -p it

git -C "$REPO" fetch origin
git -C "$REPO" worktree add -b "$BRANCH" "$WT" "origin/$BASE"
```

Then make the worktree runnable:
- Copy untracked env files the project needs (`.env`, `.env.local`, … — whatever exists in `$REPO` and is gitignored) into `$WT`. Skip this when the repo commits `.env.*.tpl` templates (values come from `op run`): copies would spread the plaintext secrets the templates replace.
- Install dependencies in `$WT` with the project's package manager (respect `.nvmrc`/`engines`, lockfile).
- Read the repo's `CLAUDE.md` / README for build, test, lint commands. Note them; every subagent gets them.

Never work in the main checkout and never commit to the default branch.

**Every subagent brief must include:** the absolute `$WT` path ("work only inside this directory; use absolute paths or `git -C $WT`"), the `$PLAN` path, the base branch, the build/test/lint commands, and the line "Do not call the advisor tool." (Each advisor call sends the agent's whole context uncached to a more expensive model; the orchestrator is the only one that consults it.)

## 1. Plan review — `dev-plan` subagent

If the user already has a plan (plan mode, pasted, a ticket), write it to `$PLAN`. Otherwise write a first draft from the request yourself.

**Classify the impact level.** After a quick look at the code the change touches, check from the top; the first level that matches wins:

- **High:** blast radius or hard to reverse. Any one is enough and overrides everything else: data schema, migration or stored data; a public API or a contract between services; auth, security, secrets, money or personal data; infrastructure, CI, deploy or dependencies; a new service or app; any effect a `git revert` doesn't undo (external systems, sent messages, deleted data).
- **Medium:** uncertainty or spread. Any one: a new feature, function, endpoint or screen; a refactor; touches more than one module or subsystem; more than one sensible approach, open questions, or no existing pattern to follow.
- **Low:** none of the above. One module, an existing pattern, a clear approach: a typo, copy or config value, a bug with a known root cause, a small addition that copies existing code.
- **Docs-only:** Low, and the diff touches only prose files (`.md`, `.mdx`, `.txt`): no code, config, CI or generated file. Agent instructions (`CLAUDE.md`, `.claude/rules/`, skills) count as prose. One non-prose file makes it Low.

Size alone doesn't decide: a 300-line rename inside one module is Low; a one-line change to an auth check is High.

| Level | Plan | Grill (step 2) | Human checkpoint | Review (step 5) |
|---|---|---|---|---|
| Docs-only | none | skip | none | you read your own diff |
| Low | you write a short plan | skip | none | simple (you) |
| Medium | `dev-plan` agent | yes | only for escalations | full (subagent) |
| High | `dev-plan` agent | yes | confirm the plan before step 3 | full (subagent) |

Docs-only: no subagents and no `$PLAN` or `$REVIEWS` (a `dev-implement-low` agent cost ~109k tokens for a two-line rule edit, rde-agentic-system #2236). Keep step 0's worktree, without installing dependencies. Make the edit and commit it yourself, read the diff once, run only the checks that read prose (a docs or context-size ratchet, a privacy check), push, and open the PR ready, not as a draft: body with Summary, Impact level and Verification, no review comment. Then turn on Auto-fix (step 6.3); steps 7 and 8 apply as usual. If the change turns out to need a non-prose file, move to Low.

Low: write `$PLAN` yourself (goal, files to change, the existing pattern it follows, how to verify), skip the `dev-plan` agent and step 2, and go to step 3. Medium and High: continue below.

Launch an `Agent` with `subagent_type: "dev-plan"`:
> Review and improve the implementation plan at `$PLAN` for the codebase at `$WT`. Read the code it touches and the code it should touch but doesn't. Check names, signatures, callers and existing patterns against the real code. Load the skill `ponytail:ponytail` and run each planned change through its ladder (needed at all? already in this codebase? stdlib/platform? installed dependency?); name the existing helper, pattern or dependency each step reuses, and cut steps nobody asked for. For a change inside a multi-step pipeline, trace what the earlier steps have already done to the data when the new step runs, and make the success criteria include at least one test with the realistic input shape (not a mock that skips those earlier steps). Return the full revised plan in markdown: goal, success criteria (how we'll verify it works), step-by-step changes with file paths, risks, and a list of open questions. Don't implement anything.

The `dev-plan` agent is read-only — write its returned plan to `$PLAN` yourself.

## 2. Grill the plan — `dev-grill` subagent

Launch an `Agent` with `subagent_type: "dev-grill"`:
> Load the skill `overfly-skills:grill-me` via the Skill tool and apply it to the plan at `$PLAN` (codebase at `$WT`, use its code-rigour section).
> Also apply `ponytail:ponytail` at its **ultra** level: besides "how does this break?", ask of every step "does the need justify this?" and cut or shrink what it doesn't.
> **You are running autonomously: do not call AskUserQuestion.** Play both sides: for every question grill-me would ask, investigate the code and answer it yourself with the option you'd recommend and a one-line reason. Resolve every open question in the plan the same way.
> Then rewrite `$PLAN` in place with all decisions folded in, and append a `## Decisions` section (question → answer → reason).
> Only if a question genuinely can't be answered from the code or common sense (business intent, product preference, credentials, irreversible external effects), list it under `## Escalations` instead of guessing.
> Reply with: the decisions list and the escalations list.

If there are escalations: ask the user with `AskUserQuestion` (recommended option first), write their answers into `$PLAN`, then continue. No escalations → continue without stopping.

High: before step 3, show the user the plan in a few lines (goal, what changes, the High trigger, risks) and ask with `AskUserQuestion` to confirm it or change it. Fold the answer into `$PLAN`.

## 3. Implement — `dev-implement` subagent

Launch an `Agent` with `subagent_type: "dev-implement"` (Low: `"dev-implement-low"`):
> Implement the plan at `$PLAN` in the worktree `$WT` (branch `$BRANCH`). Follow the plan; if reality forces a deviation, make the smallest sensible one and note it. Follow `ponytail:ponytail` (full level) for the code itself: reuse before writing, smallest complete diff, every caller covered. Also load `overfly-skills:karpathy-coding-guidelines` and keep to its Surgical Changes rule: match the surrounding code style, don't touch adjacent code, every changed line traces to the plan. Verify against the plan's success criteria with targeted checks: the tests for the files you touched, plus the app/script where relevant. Don't run the full test suite, typecheck or build; the orchestrator runs those once, alongside the review. Commit in logical commits on `$BRANCH` (don't push). The plan is classified `<level>`; if the work turns out to need more (another module, a different approach, or schema / API contract / auth / secrets / infra / dependencies when the level isn't High), stop there and report it instead of finishing. Reply with: what changed (files), deviations from the plan, verification commands and their results, anything left unverified.

**UI trigger.** The task is a *UI change* when the plan or diff touches design files (`.vue`, `.tsx`, `.jsx`, `.svelte`, `.astro`, `.html`, `.css`, `.scss`, `.less`) **and** the repo holds a `DESIGN.md` or `PRODUCT.md` (the folder holding them is the impeccable project root). Skipped otherwise: impeccable is heavy and adds nothing to backend work. For a UI change, add to the implementer brief: "Load the skill `impeccable:impeccable`. Read the project's `PRODUCT.md` and `DESIGN.md` and its `craft-floor` reference before any UI edit. New or changed styles use DESIGN.md's tokens, never a near-miss value, and respect its named rules and Don'ts. This is a refinement of the existing UI: don't run impeccable's design-changing commands (polish, bolder, …) or start its world/comp flow."

If the implementer stops on a bigger-than-planned change: move the level up, run the steps the new level adds (plan review and grill, the High checkpoint), then continue with a fresh `dev-implement` agent (brief it with what the first one reported; a Low implementer is not sent back).

## 4. Open a draft PR (orchestrator)

The final review gets posted to the PR, and the full checks run alongside round 1, so the PR exists before the first review.

**Full checks, once per task.** Right after the implementer finishes, start the repo's full checks (lint, typecheck, tests, build: whatever its CI requires) yourself in `$WT`, as one `Bash` call with `run_in_background: true`, so they run alongside the first review round. Subagents never run them: a subagent's cache expires after 5 minutes, so every long run makes it rewrite its whole context. If a check fails, hand the failures to the next fix round (step 5) as extra findings, then re-run only the failing checks. If the last fix round only touched docs or comments, re-running the fast checks (lint, format, privacy) is enough.

Push the branch and open the PR as a **draft**, without asking first and without handing Arne a `!` command. Only if auto-mode blocks the push or the PR call, say so and hand over the exact command.

```bash
git -C "$WT" push -u origin "$BRANCH"
gh pr create --repo <owner/repo> --head "$BRANCH" --base "$BASE" --draft --title "<title>" --body-file <file>
```

PR body (write to a file in your scratchpad, keep it there: step 6 updates it):
- **Summary** — what and why, 2–4 bullets
- **Diagram** — one Mermaid diagram (a ```` ```mermaid ```` block, GitHub renders it) of the most important change, right under the Summary, so a reviewer sees the shape of the change before reading the diff. Draw it from the actual diff, not from the plan. Pick the type by what changed:
  - a step added, removed or reordered in a flow or pipeline → `flowchart`
  - who calls whom, or in which order, between services, queues or external systems → `sequenceDiagram`
  - statuses and their transitions → `stateDiagram-v2`
  - tables, columns or relations → `erDiagram`
  - code moved between modules, or dependencies changed → `flowchart` with a `subgraph` per module, before next to after
  - a mix → draw only the one change a reviewer most needs to understand; never two diagrams

  Show the changed part plus just enough unchanged context to place it, at most ~12 nodes, labelled in domain words rather than file names. Mark what is new or changed with `classDef changed stroke-width:3px,stroke-dasharray:4` (no fill colours: they break in dark mode) and put a one-line legend under the diagram. Quote any label that holds punctuation (`A["parse (5 cols)"]`), or GitHub shows a parse error instead of the diagram. Skip the diagram only when there is nothing to draw (a typo, copy or config value, a one-line fix) and for a pure UI change, where a before/after screenshot does the job.
- **Impact level** — Low / Medium / High with its one-line reason, and any move up during the task (when and why)
- **Key decisions** — from the plan's `## Decisions` (only the ones a reviewer should know)
- **Review** — "review loop running", filled in by step 6
- **Verification** — commands run and results; anything not verified, stated plainly
- **Open points** — deviations, follow-ups
- **Required reviewers** — if the repo has a `CODEOWNERS` file, list the changed files it assigns to someone, and who. GitHub blocks the merge until they approve, so Arne can batch those reviews.
- the attribution line from the system reminder

Do **not** turn on Auto-fix yet: with `address_comments` on it would start fixing the review comments in parallel with the fix agent.

## 5. Review loop — code review on the PR, then fix (max 3 rounds)

Each round: the review writes its findings to `$REVIEWS/review-<k>.md`, then a fix agent reads that file, fixes, pushes and writes `$REVIEWS/fixes-<k>.md`. **Only the last review round is posted on the PR** (one comment), so the PR isn't cluttered with intermediate rounds; earlier rounds and all fix reports stay local, and step 6 summarizes them in the PR body. Keep a round counter `k`, starting at 1.

**Before round 1, re-check the level on the actual diff** (`git -C $WT diff --stat origin/$BASE...HEAD`): which modules it touches, and whether any High trigger from step 1 shows up. Move the level up if the diff is bigger than the plan was; never down. A Low task that moves up gets the full review. Planning is already behind it, so it doesn't rerun steps 1–2.

### 5a. Review — `mattpocock-skills:code-review`

The review uses Matt Pocock's two-axis review: **Standards** (the repo's documented coding standards plus Fowler's smell baseline) and **Spec** (does the diff do what the plan asked, no more, no less). Pocock doesn't hunt bugs, so add a third axis, **Correctness**, as one more sub-agent spawned in the same parallel batch. You run it yourself: load the skill via the Skill tool and follow its process, which spawns the Standards and Spec sub-agents in parallel with fresh context. Answer its questions yourself, never ask the user:

- Sub-agent type: spawn all three (Standards, Spec, Correctness) with `subagent_type: "dev-review"`.
- Fixed point: `origin/$BASE`; run its git commands with `git -C $WT`.
- Spec: `$PLAN`, plus the ticket if the task came from one.
- Correctness sub-agent brief: the diff command, commit list and `$PLAN`, plus: "Find bugs in this diff. Read the connected code, not only the hunks: callers, the data that reaches the changed code, error paths. Report (a) bugs: each with the concrete input or state that triggers it and the wrong result or crash; (b) verification gaps: a plan success criterion with no real check behind it, or a test that mocks away the thing it claims to test (targeted checks are expected; the full suite runs separately); (c) code that reimplements an existing helper, the stdlib or an installed dependency (name it). Only findings you can back with a concrete scenario or a pointer; no style comments. Under 400 words."
- Add to all three sub-agent briefs: "This is review round `<k>` of 3 on PR `<url>`. From round 2 on, first read the earlier reviews and fix reports (`$REVIEWS/review-*.md`, `$REVIEWS/fixes-*.md`): check that each claimed fix really landed, and don't re-raise a finding the fixer skipped with a sound reason. Do not call the advisor tool. Do not edit files."
- **Design axis (UI changes only, see the UI trigger in step 3; every level).** You run it yourself, no sub-agent. (1) Run impeccable's mechanical detector over the changed design files from the impeccable project root: `"$(ls -d ~/.claude/plugins/cache/impeccable/impeccable/*/skills/impeccable | sort -V | tail -1)/scripts/impeccable" detect --json <changed design files>`. If the launcher is missing or fails, say so in the report and skip (1). (2) Check the diff's new styles against `DESIGN.md`: hardcoded values that should be tokens or are near-misses of one, and breaks of its named rules or Don'ts. A full `/impeccable critique` needs a rendered page and stays manual. Tags: a detector finding on contrast, legibility, overflow or broken content is must-fix; token drift or a DESIGN.md rule/Don't broken is should-fix; taste-level detector findings are nits.

Levels:

- **Low:** simple review, by you, no sub-agents. Also require that the implementer reported no deviations and its verification passed; otherwise do the full review. Read the skill, check the diff along all three axes yourself, and write the report in the same format.
- **Medium and High:** the full skill, as above plus the Correctness sub-agent (new sub-agents each round, so they aren't anchored on their last verdict).

Tag every finding for the loop, within its axis (don't merge or rerank across axes, as the skill says):
- **must-fix:** a hard Standards violation; a Spec requirement missing, partial, or implemented wrong; a Correctness bug; a success criterion with no real verification.
- **should-fix:** a smell (always a judgement call); scope creep beyond the spec; a reimplemented helper; a weak test that still checks something real.
- **nit:** anything smaller.

Write the aggregated report to `$REVIEWS/review-<k>.md`. Format: heading `## Code review — round <k>/3`, then the `## Standards`, `## Spec` and `## Correctness` sections (plus `## Design` for a UI change) with numbered findings, each with `file:line`, its tag, the problem and the concrete fix; end with the skill's one-line summary (extended to the third axis) and the line `Must-fix: <count>`. If clean, write the heading and `No findings.`

### 5b. Decide

- **No must-fix and no should-fix:** the loop is done → step 6.
- **No must-fix, only should-fix (and nits):** run one last fix (5c) without another review, then step 6. Small changes don't earn another round.
- **Must-fix present (or a full check failed):** run the fix (5c). Then, if `k < 3`, set `k = k + 1` and go back to 5a. If `k = 3`, stop after this fix: the round-3 fixes are not reviewed again, and step 6 says so on the PR.

Whenever this decision ends the loop (the first two cases, or `k = 3`), this round's review is the last one: post it as the PR's single review comment with `gh pr comment <N> --repo <owner/repo> --body-file $REVIEWS/review-<k>.md`. Post it before running that last fix, so the comment shows what the fix answers. Never post an earlier round.

### 5c. Fix — `dev-implement` subagent

Launch an `Agent` with `subagent_type: "dev-implement"` (Low: `"dev-implement-low"`), new each round:

> In worktree `$WT` (branch `$BRANCH`), apply the findings of the review at `$REVIEWS/review-<k>.md`. <Add any failing full-check output here.> Fix all must-fix and should-fix items from every section (Standards, Spec, Correctness, and Design when present); fix nits only if trivial. If you disagree with a finding, skip it and say why. Before you extract, move or merge a helper into a shared place, grep the whole repo for an existing exported one and reuse it (PINKSUN-1735: a 'consolidate the duplicates' finding produced a third copy of `germanDate`, which Arne caught in review). Keep to Karpathy's Surgical Changes rule: change only what the findings require, nothing adjacent. Re-run the targeted checks for the files you changed (not the full suite). Commit the fixes and push (`git -C $WT push`). Then write `$REVIEWS/fixes-<k>.md`, heading `## Fixes — round <k>/3`, listing each finding as fixed (with the commit) or skipped (with the reason), plus the verification results. Do not comment on the PR. Reply with the same list.

## 6. Finish the PR (orchestrator)

When the loop ends and the full checks are green:

1. Update the PR body's **Review** section (`gh pr edit <N> --body-file <file>`) from the files in `$REVIEWS`: rounds run, whether it ended clean or hit the 3-round limit, findings fixed / skipped with reasons per round (the earlier rounds exist only here), and plainly any must-fix still open or last-round fixes that were not reviewed again. If the fix rounds changed what the **Diagram** shows, redraw it in the same edit.
2. Mark it ready: `gh pr ready <N> --repo <owner/repo>`.
3. Turn on Auto-fix without asking: in the Claude desktop app, call `mcp__ccd_pr__get_status` (bind with `mcp__ccd_pr__bind_pr` if it does not report the PR), then `mcp__ccd_pr__set_monitor` with `auto_fix: true`, `address_comments: true` and the PR's url. Arne wants it on every PR (Code tab has no global default). Outside the desktop app (tools absent), skip this. With Auto-fix on, never poll CI yourself.

Arne merges: never merge a PR yourself unless he names it explicitly ("merge 12"). On "merge N", merge with plain `gh pr merge N --<method>` once all required checks are green; a BLOCKED merge state usually just means a required check is still running, so check `statusCheckRollup` before assuming a missing approval (rde-agentic-system: 0 approvals required on `main` and `production`, no CODEOWNERS, as of 2026-11-19). Do NOT run `--admin` yourself: the auto-mode classifier refuses it as overriding oversight even on his explicit "merge". If a real blocker remains, hand him the command or suggest auto-merge (`gh pr merge N --auto --<method>`). Use a method the repo allows (`gh api repos/<owner/repo> -q '{squash: .allow_squash_merge, merge: .allow_merge_commit, rebase: .allow_rebase_merge}'`; rde-agentic-system allows only `--merge`/`--rebase`); only with all required checks green, never past a red check. Repo settings, rulesets and branch deletion on GitHub also stay with him.

Then tell the user: PR link, a 3-line summary, how the review loop ended (rounds, anything open), that Auto-fix is on, and that the worktree stays at `$WT` until the PR is merged.

## 7. Clean up after merge (orchestrator)

As soon as the PR is merged (by Arne, or by you on his explicit "merge N"), remove the worktree and the local branch, without asking:

```bash
git -C "$REPO" fetch --prune origin
git -C "$REPO" merge-base --is-ancestor "$BRANCH" "origin/$BASE"   # must succeed, otherwise stop
git -C "$REPO" worktree remove "$WT"     # no --force; if it refuses (uncommitted or untracked files), stop and report
git -C "$REPO" branch -D "$BRANCH"       # safe after the ancestor check; -d fails when the main checkout sits on another branch
rm -rf "$PLAN" "$REVIEWS"                # only if nothing else references them
```

- Before removing, stop any local server running from that worktree (e.g. `lsof -ti tcp:3000 | xargs kill`), and delete secret files you created there (e.g. `.env.local`).
- Only clean up worktrees that this session created. Leave worktrees from other sessions or for unmerged work alone, even under the same `.worktrees/` folder.
- Deleting the remote branch on GitHub stays with Arne (or the repo's "delete branch on merge" setting).

## 8. Learn (orchestrator, right after step 7)

After every merged PR, spend one short pass on what this task taught, so the next run starts smarter. Look back over the task for:

- **Corrections from Arne** ("no, not like that", a reverted decision) and choices he confirmed without pushback.
- **Surprises from the environment**: a command, flag or setting that didn't work as expected (merge method, a blocked permission, a required reviewer, an env quirk), and what fixed it.
- **Wasted round trips**: a subagent that had to come back for something the brief should have said, a step done twice, a wrong assumption that cost time.
- **Facts about the repo or its deploy** that aren't written down anywhere (manual steps a deploy doesn't do, naming differences between environments, who must review what).

Sort each finding into exactly one place, or drop it:

| Finding is about… | Goes to | How |
|---|---|---|
| how Arne wants to work, or a fact about a project/system not in the repo | memory | one file per fact, linked from `MEMORY.md`; update an existing file instead of duplicating |
| this pipeline itself (a missing step, a brief that keeps lacking something, a check that should happen earlier) | this skill | edit `SKILL.md` directly, smallest change that would have prevented it |
| how the repo works, for everyone (deploy, review, gotchas) | the repo's `CLAUDE.md` / docs | **propose** it to Arne as a small PR; never commit to the repo's instructions on your own |
| only this task | nowhere | drop it |

Rules for this step:

- Only record what is non-obvious and likely to recur. A finding that the code, git history or the repo's docs already state is not a learning.
- Write the *why* next to the rule, so a later session can judge edge cases.
- Edit or delete stale entries you notice on the way; a wrong memory is worse than none.
- Keep it short: usually zero to three findings. Don't invent learnings to fill the step.
- Report what you saved in one or two lines (where it went, one sentence each). If nothing was worth keeping, say so in one line.

When several PRs merge in one session, do this pass once per PR or once at the end of the session, but do it before the session ends.

## Rules

- Report outcomes honestly: failing tests, skipped findings, unverified parts go into the PR body, not under the rug.
- If a subagent's result is missing something its brief asked for, send it back via `SendMessage` rather than filling the gap yourself.
- If the user says "quick fix, skip the workflow" (or similar), do what they say for that task.
