---
name: analyze-issue
description: Analyze a GitHub issue for validity, priority, repository ownership, and recommended next action.
---

Use concise language and follow root `AGENTS.md` first.

### Step 1: Gather issue information

Collect issue body, comments, reproduction context, and reported environment/version details.

For bug reports, check whether issue template data includes:
- whether user synced to latest version
- commit hash / version baseline
- runtime environment and reproduction steps
- logs or error messages

### Step 2: Answer 4 core questions

1. Is the version baseline clear?
2. Is the issue real and verifiable?
3. Is it within repository responsibility?
4. Is immediate action justified?

### Step 3: Validate with repository evidence

- Read related code, config, tests, scripts, workflows, and docs.
- If issue touches API, data fallback, reports, notifications, auth, desktop, or release flows, explicitly state impact surface.
- Determine whether this is a real bug, environment/config issue, usage issue, or external dependency issue.
- If it may already be fixed, verify current code instead of relying on issue text.

### Step 4: Produce conclusion

Include at least:
- `Version baseline`: latest / not-latest / missing
- `Reasonable`: yes/no + reason
- `Is issue`: yes/no + reason
- `Easy to fix`: yes/no + difficulty
- `Verdict`: valid / partially valid / invalid
- `Category`: bug / feature / docs / question / external
- `Priority`: P0 / P1 / P2 / P3
- `Difficulty`: easy / medium / hard
- `Recommended action`: fix now / schedule fix / docs clarification / close

### Step 5: Write analysis doc

Save to `.claude/reviews/issues/issue-<number>.md`.

### Allowed without extra confirmation

- fetch issue details/comments
- inspect code/config/workflows/docs
- generate analysis document

### Ask user first before

1. adding/modifying labels
2. posting an issue comment
3. closing an issue
4. starting implementation fix
