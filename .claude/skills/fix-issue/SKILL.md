---
name: fix-issue
description: Implement a fix based on issue analysis, and provide validation, risk, and rollback details under repository rules.
---

Prefer running `/analyze-issue <issue_number>` first so the problem is confirmed and scoped.

### Step 1: Confirm analysis baseline

Check whether `.claude/reviews/issues/issue-<number>.md` exists. If not, run issue analysis first or include a minimal analysis baseline in the current fix.

### Step 2: Choose a safe workflow

- By default, make minimal task-related changes in the current working tree.
- Do not run `git pull` by default.
- Do not switch branches or rewrite the user's current working state by default.
- If the user explicitly asks for a branch, perform only the minimum required branch operations.

### Step 3: Implement the fix

- Locate relevant files based on issue conclusions.
- Reuse existing modules, config entry points, scripts, and tests.
- Keep default behavior backward compatible; avoid breaking fallback / fail-open behavior.
- If the fix affects user-visible behavior, config semantics, CLI/API, deployment, notification, or report structure, also update related docs, `docs/CHANGELOG.md`, and `.env.example`.
- When adding a changelog item in `[Unreleased]`, append one flat line: `- [Type] Description`, where `[Type]` is one of `[Feature]/[Improvement]/[Fix]/[Docs]/[Test]/[chore]`. Use `[Fix]` only for bug fixes. Do **not** add `###` subheadings inside `[Unreleased]`.
- `README.md` should stay focused on project positioning and top-level usage; avoid unnecessary expansion.
- Detailed module behavior and edge semantics should be documented in `docs/*.md`.

### Step 4: Validate by change surface

Follow `AGENTS.md` validation matrix:

- Backend first: `./scripts/ci_gate.sh`
- Minimum backend requirement: `python -m py_compile <changed_python_files>`
- Frontend: `cd apps/dsa-web && npm ci && npm run lint && npm run build`
- Desktop: build Web first, then Desktop

If full validation cannot be completed, record gaps, reasons, and potential risks.

### Step 5: Update issue analysis document

Update `.claude/reviews/issues/issue-<number>.md` with:
- changed files and key change points
- executed validation
- unexecuted validation
- risk points
- rollback approach

### Step 6: Follow-up actions requiring confirmation

Only perform these after explicit user confirmation:
- create/switch branch
- push to remote
- create PR
- reply/close issue

Allowed by default:
- read/analyze code
- apply minimal task-related fix
- run non-destructive local validation
- update local issue analysis docs
