# AGENTS.md: electiondb

Main instruction file for AI agents working in this repository. `CLAUDE.md` only links here.

## Project
- **electiondb**: a small voter-list search website for a local election (2019/2020, ward 30 is the default in code). Users search a MySQL table `voter_lists` by name, NID, date of birth, parents' names, or ward + serial number. UI text is Bangla.
- Plain PHP (no framework) + MySQLi, Bootstrap 3 CSS, no build step, no Composer, no npm.
- Status: **retired**. The owner's README says the database (an export from an Android app) no longer exists.

## Read first
1. `docs/README.md` (docs index)
2. `docs/architecture.md` and `docs/structure.md` before changing code
3. `docs/analysis.md` for known problems (security issues are listed there)
4. `docs/tasks/index.md` for open tasks
5. `docs/logs/`: **do not read unless needed**; open a log only through `docs/logs/index.md`.

## Rules
- Follow `skills/task-log-manage/SKILL.md` for every task: create or update the task first, write a log when it is done.
- Prepare backend (PHP, SQL) and frontend (pages, CSS) tasks before starting work.
- All plans, tasks and logs live under `docs/`.
- The data is personal (names, parents, NID, date of birth, address). Never commit a database dump, sample with real people, or credentials.
- Use prepared statements and `htmlspecialchars()` in any new or changed query/output.
- Code comments and docs in English.

## Run and check
- Local run: see `README.md`.
- Lint: `find . -name '*.php' -not -path './.git/*' -exec php -l {} \;`
- No automated tests exist.

## Git
- Default branch: `master`.
- Commit identity used by the owner: name `asifulmamun`.
