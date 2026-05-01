# AGENTS.md

This file defines the default development workflow constraints for this repository. The goals are to reduce repetitive communication, reduce rework, and keep changes aligned with the current project structure.

If this file is inconsistent with scripts, workflows, or the current code state in the repository, prioritize what is actually executable, and update relevant documentation within related changes to prevent further rule drift.

## 1. Hard Rules

- Follow existing directory boundaries:
  - Backend logic should primarily live in `src/`, `data_provider/`, `api/`, `bot/`
  - Web frontend changes belong in `apps/dsa-web/`
  - Desktop changes belong in `apps/dsa-desktop/`
  - Deployment and pipeline changes belong in `scripts/`, `.github/workflows/`, `docker/`
- Do not run `git commit`, `git tag`, or `git push` without explicit confirmation.
- Use English for commit messages, and do not add `Co-Authored-By`.
- Do not hardcode secrets, accounts, paths, model names, ports, or environment-specific branching logic.
- Prefer reusing existing modules, configuration entry points, scripts, and tests; do not create parallel implementations.
- Default to stability over “incidental optimization”; avoid refactors, abstractions, or infrastructure migrations unless directly required by the current task.
- When adding a new configuration item, you must update `.env.example` and related documentation.
- If a change affects user-visible capabilities, CLI/API behavior, deployment method, notification method, or report structure, you must also update relevant docs and `docs/CHANGELOG.md`.
- In `docs/CHANGELOG.md`, the `[Unreleased]` section must use a **flat format**: one item per line in the format `- [Type] Description`, where type must be one of: `Feature` / `Improvement` / `Fix` / `Docs` / `Test` / `chore`; **do not add `###` category headings inside `[Unreleased]`**, to reduce merge conflicts across concurrent PRs. During release, maintainers will consolidate and reorganize into the formal headed format.
- `README.md` is only for project positioning, core capability overview, quick start, major entry points, sponsorship/cooperation, and other homepage-level information. Avoid updating README unless necessary to prevent continuous bloat.
- For detailed module behavior, page interactions, topic-specific configuration, troubleshooting guidance, field contracts, implementation semantics, and boundary conditions, prefer updating `docs/*.md` or topic documentation instead of README.
- When changing one of a bilingual documentation pair (Chinese/English), evaluate whether the other should be synchronized. If not synchronized, explain why in the delivery notes.
- For comments, docstrings, and log messages, prioritize clarity and accuracy. English is not mandatory, but wording should match the file context.

## 2. AI Collaboration Asset Governance

- `AGENTS.md` is the single source of truth for AI collaboration rules in this repository.
- `CLAUDE.md` must be a symlink to `AGENTS.md` for Claude ecosystem compatibility.
- `.github/copilot-instructions.md` and `.github/instructions/*.instructions.md` are mirrors or layered supplements for GitHub Copilot / Coding Agent. If they conflict with this file, `AGENTS.md` takes precedence.
- Collaboration skills are stored in `.claude/skills/`, and analysis artifacts are stored in `.claude/reviews/`. The former can be committed; the latter is treated as local output by default.
- Root-level `SKILL.md` and `docs/openclaw-skill-integration.md` are product or external integration docs, not the source of truth for repository collaboration rules.
- If `.agents/skills/` or other agent-specific directories are added in the future, you must first define a single source of truth, then sync through scripts or mirroring. Long-term manual maintenance of multiple semantically equivalent copies is prohibited.
- When modifying AI collaboration governance assets, run:

```bash
python scripts/check_ai_assets.py
```

## 3. Repository Quick Overview

- Project positioning: an intelligent stock analysis system covering A-shares, Hong Kong stocks, and U.S. stocks.
- Main flow: fetch data -> technical analysis/news retrieval -> LLM analysis -> generate report -> send notifications.
- Key entry points:
  - `main.py`: main entry point for analysis tasks
  - `server.py`: FastAPI service entry point
  - `apps/dsa-web/`: web frontend
  - `apps/dsa-desktop/`: Electron desktop app
  - `.github/workflows/`: CI, release, daily tasks
- Core responsibilities:
  - `src/core/`: main workflow orchestration
  - `src/services/`: business service layer
  - `src/repositories/`: data access layer
  - `src/reports/`: report generation
  - `src/schemas/`: schema / data structures
  - `data_provider/`: multi-source adaptation and fallback
  - `api/`: FastAPI API
  - `bot/`: bot integrations
  - `scripts/`: local scripts
  - `.github/scripts/`: GitHub automation scripts
  - `tests/`: pytest tests
  - `docs/`: documentation and explanations

## 4. Common Commands

### Run the app

```bash
python main.py
python main.py --debug
python main.py --dry-run
python main.py --stocks 600519,hk00700,AAPL
python main.py --market-review
python main.py --schedule
python main.py --serve
python main.py --serve-only
uvicorn server:app --reload --host 0.0.0.0 --port 8000
```

### Backend validation

```bash
pip install -r requirements.txt
pip install flake8 pytest
./scripts/ci_gate.sh
python -m pytest -m "not network"
python -m py_compile <changed_python_files>
```

### Web / Desktop

```bash
cd apps/dsa-web
npm ci
npm run lint
npm run build

cd ../dsa-desktop
npm install
npm run build
```

### PR / CI evidence

```bash
gh pr view <pr_number>
gh pr checks <pr_number>
gh run view <run_id> --log-failed
```

## 5. Default Workflow

1. Determine task type first: `fix / feat / refactor / docs / chore / test / review`
2. Read existing implementation, config, tests, scripts, workflows, and docs before changing anything.
3. Identify the change boundary: Backend / API / Web / Desktop / Workflow / Docs / AI collaboration assets.
4. Check whether the task touches high-risk areas first: config semantics, API / Schema, data-source fallback, report structure, auth, scheduling, release flow, desktop startup chain.
5. Make only the minimum changes directly required by the task. Do not bundle unrelated refactors.
6. If docs/scripts/workflow descriptions are inconsistent, trust actual code and workflow behavior first, then decide whether to fix docs opportunistically.
7. After changes, run checks according to the validation matrix below.
8. Final delivery should, by default, include:
   - what changed
   - why this approach was chosen
   - validation status
   - unvalidated items
   - risk points
   - rollback method

## 6. Validation Matrix

### CI coverage principles

Current repo CI primarily includes:

| Check | Source | Description | Blocking |
| --- | --- | --- | --- |
| `ai-governance` | `.github/workflows/ci.yml` | validates the relationship among `AGENTS.md` / `CLAUDE.md` / `.github` instructions / `.claude/skills` | Yes |
| `backend-gate` | `.github/workflows/ci.yml` | runs `./scripts/ci_gate.sh` | Yes |
| `docker-build` | `.github/workflows/ci.yml` | Docker build and key module import smoke checks | Yes |
| `web-gate` | `.github/workflows/ci.yml` | runs `npm run lint` + `npm run build` when frontend changes are present | Yes (when triggered) |
| `network-smoke` | `.github/workflows/network-smoke.yml` | `pytest -m network` + `test.sh quick` | No (observability) |
| `pr-review` | `.github/workflows/pr-review.yml` | PR static checks + AI review + auto labels | No (auxiliary) |

If the PR already has relevant CI results, you can cite them directly. If CI does not cover the changed surface, or local and CI environments differ significantly, supplement with local validation and note the gaps.

### Execute by change surface

- Python backend changes:
  - Scope: `main.py`, `src/`, `data_provider/`, `api/`, `bot/`, `tests/`
  - Preferred: `./scripts/ci_gate.sh`
  - Minimum: `python -m py_compile <changed_python_files>`
  - If affecting API, task orchestration, report generation, notification sending, data-source fallback, auth, or scheduling, delivery notes must explicitly state whether those paths were covered.

- Web frontend changes:
  - Scope: `apps/dsa-web/`
  - Default: `cd apps/dsa-web && npm ci && npm run lint && npm run build`
  - If involving API integration, routing, state management, Markdown/chart rendering, or auth state, delivery notes must explicitly cover integration surfaces and uncovered risks.

- Desktop changes:
  - Scope: `apps/dsa-desktop/`, `scripts/run-desktop.ps1`, `scripts/build-desktop*.ps1`, `scripts/build-*.sh`, `docs/desktop-package.md`
  - Default: build Web first, then Desktop
  - If platform constraints prevent complete validation, clearly state whether Web build artifacts, Electron builds, and release workflow impacts were validated.

- API / Schema / auth linked changes:
  - Scope: `api/**`, `src/schemas/**`, `src/services/**`, `apps/dsa-web/**`, `apps/dsa-desktop/**`
  - Must at least cover corresponding backend validation + affected client build validation.
  - If involving login, cookies, sessions, polling status, field additions/removals, or enum changes, compatibility impact must be explicitly described.

- Documentation and governance file changes:
  - Scope: `README.md`, `docs/**`, `AGENTS.md`, `.github/copilot-instructions.md`, `.github/instructions/**`, `.claude/skills/**`
  - Code tests are not mandatory.
  - Must verify commands, config items, filenames, and workflow names are consistent with the actual repository.
  - When AI collaboration governance assets are changed, run `python scripts/check_ai_assets.py`.

- Workflow / script / Docker changes:
  - Scope: `.github/**`, `scripts/**`, `docker/**`
  - Run local validation closest to the change surface.
  - In delivery notes, state which pipeline, release path, or deployment path is affected.
  - If Docker / GitHub Actions validation was not run, explicitly state why and the potential risk.

- Network or third-party dependency changes:
  - Run offline or deterministic checks first.
  - Prioritize confirming whether timeout, retry, fallback, exception wording, and degradation paths still hold.
  - If online validation was not run, the reason must be explicitly stated.

## 7. Stability Guardrails

- Config and runtime entry points:
  - When changing `.env` semantics, defaults, CLI args, service startup method, or scheduling semantics, evaluate impact across local run, Docker, GitHub Actions, API, Web, and Desktop.
  - Prefer new config designs that “run without configuration, enhance with configuration” to avoid stacked toggles and mutually exclusive modes.

- Data sources and fallback:
  - When changing `data_provider/`, pay attention to source priority, failure degradation, field normalization, caching, and timeout strategy.
  - A single data-source failure should not crash the full analysis flow unless fail-fast is explicitly required.

- API / Web / Desktop compatibility:
  - When changing API / Schema / auth / report payloads, verify backend, Web, and Desktop compatibility together.
  - Prefer adding fields, preserving old fields, or adding compatibility layers to avoid silent breaking changes for existing clients.

- Reports / Prompt / notifications:
  - When changing report structure, prompts, extractors, notification templates, or bot chains, verify upstream inputs remain compatible with downstream consumers.
  - A single notification channel failure should not crash the main analysis flow unless fail-fast is explicitly required.
  - If `EXTRACT_PROMPT` in `src/services/image_stock_extractor.py` is modified, include the complete latest prompt in the PR description.

- Workflow / release / packaging:
  - When changing auto-tagging, releases, Docker publishing, daily analysis, or desktop packaging flows, evaluate trigger conditions, artifact paths, permission boundaries, and rollback method.
  - Keep auto-tagging opt-in by default: version bump is triggered only when commit title contains `#patch`, `#minor`, or `#major`, unless a release strategy change is explicitly required.

## 8. Issue / PR / Skill Workflow

- Existing skills in this repository (reuse first when applicable):
  - `.claude/skills/analyze-issue/SKILL.md`
  - `.claude/skills/analyze-pr/SKILL.md`
  - `.claude/skills/fix-issue/SKILL.md`
- If the task is explicitly issue analysis, PR review, or issue fixing, prioritize the corresponding skill and store outputs in `.claude/reviews/`.
- Commands, templates, validation order, and delivery structure in skills must stay consistent with `AGENTS.md`.
- Skills should default to reading CI / workflow evidence first, then decide whether local validation is needed.
- Skills must not by default execute `git pull`, `git push`, `git tag`, `gh pr create`, or other operations that change remote or current branch state; such operations require user confirmation.
- Default PR review sequence:
  1. Necessity
  2. Relevance
  3. Description completeness (against `.github/PULL_REQUEST_TEMPLATE.md`)
  4. Validation evidence
  5. Implementation correctness
  6. Merge decision
- For `fix` PRs, must explain: original issue, root cause, fix details, regression risk.
- Merge-blocking conditions:
  - correctness or security issues
  - blocking CI failures
  - substantial mismatch between PR description and actual changes
  - missing rollback plan

## 9. Delivery and Release

- Default delivery structure:
  - `What changed`
  - `Why this change`
  - `Validation status`
  - `Unvalidated items`
  - `Risk points`
  - `Rollback method`
- For `docs` tasks, you may directly state: `Docs only, tests not run`, but still need to specify whether commands and filenames were verified.
- Auto-tagging is disabled by default. Version bump triggers only when commit title contains `#patch`, `#minor`, or `#major`.
- Manual tags must be annotated tags.
- User-visible changes should preferably merge via PR, with labels and validation notes completed.
