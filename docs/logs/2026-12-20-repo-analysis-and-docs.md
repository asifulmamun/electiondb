> **DO NOT READ unless needed.** History only. Open through `docs/logs/index.md` when the current task needs it.

# 2026-12-20: Repository analysis and documentation

## Done
- Read all source files and the full git history (62 commits, 2020-01-27 to 2020-12-21).
- Ran `php -l` on every PHP file: no syntax errors.
- Wrote `docs/` (analysis, architecture, structure, empty tasks and plans, logs), `AGENTS.md`, `CLAUDE.md`, `skills/task-log-manage/SKILL.md`, and a new `README.md`.

## Files changed
Docs and agent files only. No application code changed.

## Open issues
See `docs/analysis.md` "Findings and known problems": hard-coded login in public history, login not enforced, DB settings fetched over HTTP, SQL injection, XSS, personal data exposure.
