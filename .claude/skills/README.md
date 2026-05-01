# Skills Directory

This directory stores repository-level collaboration skills and is treated as version-controlled project assets.

- Source of truth: repository root `AGENTS.md`
- Compatibility entry: root `CLAUDE.md` (must be a symlink to `AGENTS.md`)
- Skills in this directory must remain consistent with `AGENTS.md`
- `.claude/reviews/` stores local analysis artifacts and is not a governance source of truth

If additional agent directories are added in the future (such as `.agents/skills/` or `.github/skills/`), define a single source of truth first, then sync via scripts or mirroring. Do not manually maintain multiple long-lived equivalent copies.
