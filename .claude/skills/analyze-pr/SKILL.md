---
name: analyze-pr
description: Analyze a GitHub PR for necessity, description completeness, validation evidence, risk, and merge readiness.
---

Use concise language. Prioritize root `AGENTS.md` and `.github/PULL_REQUEST_TEMPLATE.md`.

### Step 1: Collect PR baseline

Gather PR metadata, diff, comments, and CI status.

If CI failed, inspect failed logs first before re-running checks locally.

### Step 2: Check description completeness

Compare PR description against `.github/PULL_REQUEST_TEMPLATE.md`.

If PR affects model/API compatibility semantics, fixed request parameters, OpenAI-compatible routing, YAML aliasing, fallback behavior, or runtime config persistence/migration/cleanup, also check whether description includes:
- official source links/announcements
- locked dependency/runtime compatibility scope
- validated call-chain coverage
- whether old config is preserved/migrated/rewritten
- minimal rollback path (usually reverting the PR)

### Step 3: Prefer CI and diff evidence

- Use `gh pr checks`, PR diff, existing tests, and workflow logs first.
- Run minimal local checks only if CI does not cover changed areas or cannot determine risk.
- Do not switch branches or run `gh pr checkout` by default.

If local validation is required, choose closest checks by surface:
- Backend: `./scripts/ci_gate.sh` or `python -m py_compile <changed_python_files>`
- Frontend: `cd apps/dsa-web && npm ci && npm run lint && npm run build`
- Desktop: build Web first, then Electron

### Step 4: Evaluate correctness and risk

Focus on:
- solves a concrete problem without unrelated changes
- does not break API / Schema / Web / Desktop compatibility
- does not break fallback/degradation paths, notifications, or release flow
- no obvious logic bugs, swallowed exceptions, security issues, or undocumented config semantic changes

### Step 5: Generate review doc

Save to `.claude/reviews/prs/pr-<number>.md`.

### Allowed without extra confirmation

- fetch PR metadata/diff/comments/CI status
- inspect related code/template/workflow/docs
- run minimal local validation when necessary
- write review document

### Ask user first before

1. posting review comments
2. approving/blocking merge in remote workflow
3. closing PR
