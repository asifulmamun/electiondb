# Project analysis

Analysed 2026-12-20 (Asia/Dhaka). Docs only; no code was changed.

## What it is
A mobile-friendly search site for a voter list, built for a local election in Bangladesh ("Election 2019" in the README; the page footer says a visitor counter was added after the election on 5 Feb 2020). A volunteer types a name, NID number, date of birth, parents' names, or ward + voter serial number, and the site lists matching voters with their serial number, polling centre, area, holding number and ward. The default ward in the code is 30.

The page footer credits the idea to a named local person and the development to Al Mamun (asifulmamun). It was hosted on a subdomain of the NRB Rights Movement site (`election.nrbrightsmovement.com`).

The owner's README (Dec 2020) says the database was an export from an Android app, that it no longer exists, and that the project is no longer needed.

## History (from git)
- 62 commits, all by the owner (as `asifulmamun` and `Al Mamun`).
- 2020-01-27: first commit "election db ok".
- 2020-01-28 to 2020-01-30: search pages, parents/serial search, login page, logo, menu, ward search.
- 2020-02-01: date-of-birth search and nav.
- 2020-02-05: visitor counter (Web-Stat) added after the election.
- 2020-12-21: README added, noting the project is not needed any more.
- One branch: `master`. Public repository.

## Tech
- PHP 5.6/7+ with `mysqli`, MySQL/MariaDB (utf8). All files pass `php -l` (PHP 8 here).
- Bootstrap 3 CSS (local), Font Awesome 4.7 and Google Fonts (Galada) from CDNs, small inline JS for the hamburger menu.
- No framework, no package manager, no tests, no build step.

## Findings and known problems
Recorded only. Nothing was fixed.

1. **Hard-coded login in public history.** `login/login.php` compares the submitted ID and password with literal values written in the file. The repository is public, so those values are public. Treat them as burned.
2. **Login is not enforced.** The session check at the top of `header.php` is commented out, so every search page is open to anyone. `login.php` sets a session flag that nothing reads.
3. **Login echoes credentials.** On a failed login, `login.php` prints the submitted ID and password back to the page, and references an undefined `$device`.
4. **DB credentials fetched over plain HTTP.** `configuration/connection.php` reads host, user, password and database name from a JSON file on a remote website (`http://election.nrbrightsmovement.com/assets/infoServier.json`). Anyone who can open that URL gets the database login. The value was not fetched during this analysis.
5. **SQL injection.** Every search page puts raw `$_POST` values into `LIKE '%...%'` queries. No escaping or prepared statements.
6. **Stored/reflected XSS.** Database values are echoed without `htmlspecialchars()`.
7. **Personal data exposure.** The table holds names, parents' names, NID, date of birth, address and holding numbers for a whole ward. With no working login, the site exposed this to anyone with the link. No dump of this data is in the repository.
8. **Code duplication.** Seven search pages repeat the same results table and the same `BanglaConverter` class; only the form and the SQL differ.
9. **`session_start()` after output.** `header.php` prints `<!DOCTYPE html>` before `session_start()`, which can trigger "headers already sent" warnings.
10. **Mixed content.** The logo and config JSON load over `http://` from the old host; both break if that host is gone.
11. **No schema file.** The `voter_lists` table is not defined anywhere in the repo; columns are inferred from the code (see `architecture.md`).

## Verdict
A small, retired, single-purpose tool. Safe to keep as an archive. If it is ever revived, fix items 1 to 7 first and rotate any credential that was ever used.
