# electiondb

Election User Info Search or Management System.

A small website to search a voter list for a local election in Bangladesh (Election 2019; used around the Feb 2020 vote). You search by name, NID number, date of birth, father's or mother's name, or ward + voter serial number, and it shows the voter's serial number, polling centre, area, holding number and ward. The interface is in Bangla.

> **Status: retired.** The database was an export from an Android app. That database no longer exists, so this project is no longer needed. (Owner's note, Dec 2020.)

## Who made it and when
- Developer: **Al Mamun** ([@asifulmamun](https://github.com/asifulmamun)), the only committer.
- Built 27 Jan 2020 to 5 Feb 2020 (62 commits); README added 21 Dec 2020.
- Hosted then on a subdomain of the NRB Rights Movement website.

## Tech
Plain PHP + MySQLi, MySQL/MariaDB, Bootstrap 3 CSS. No framework, no Composer, no npm, no build step.

## Pages
| Page | Search by |
| --- | --- |
| `index.php` | NID or own name |
| `dob.php` | Name + date of birth |
| `father-own.php` | Father's name + own name |
| `father.php` | Father's name |
| `mother.php` | Mother's name |
| `father-mother.php` | Father's + mother's name |
| `sl-number.php` | Voter serial + ward number |
| `login/` | Login form (not enforced) |

## Run it locally (step by step)
No data ships with this repo. You need your own test data.

1. Install PHP 7.4+ with the `mysqli` extension, and MySQL or MariaDB.
2. Clone the repo:
   ```bash
   git clone https://github.com/asifulmamun/electiondb.git
   cd electiondb
   ```
3. Create a database and the table the code expects (no schema file is committed; this one is rebuilt from the code):
   ```sql
   CREATE DATABASE electiondb CHARACTER SET utf8 COLLATE utf8_general_ci;
   USE electiondb;
   CREATE TABLE voter_lists (
     id INT AUTO_INCREMENT PRIMARY KEY,
     name VARCHAR(255), father VARCHAR(255), mother VARCHAR(255),
     sl_no VARCHAR(20), nid VARCHAR(30), center VARCHAR(255),
     area VARCHAR(255), holding VARCHAR(50), dob VARCHAR(20), ward_no VARCHAR(10)
   ) DEFAULT CHARSET=utf8;
   ```
   Add a few made-up rows. Use Bangla for names and `dd/mm/yyyy` for `dob`.
4. Point the app at your database. `configuration/connection.php` reads its settings from a JSON file at a remote URL that is no longer available. For a local run, change that URL on your machine to a local file, e.g. create `local-db.json`:
   ```json
   {"servername": "127.0.0.1", "dbusername": "root", "dbpassword": "", "dbname": "electiondb"}
   ```
   and load `__DIR__ . '/../local-db.json'` instead of the remote URL. Do not commit this change or the JSON file.
5. Start PHP's built-in server from the repo root:
   ```bash
   php -S localhost:8000
   ```
6. Open http://localhost:8000 and search.

Lint check: `find . -name '*.php' -not -path './.git/*' -exec php -l {} \;`

## Known problems
This is old code with serious security issues (hard-coded login in history, login not enforced, SQL injection, XSS, DB settings loaded over plain HTTP). Do not put it online with real voter data. Details: [docs/analysis.md](docs/analysis.md).

## Docs
- [docs/README.md](docs/README.md): docs index (analysis, architecture, structure, tasks, plans, logs)
- [AGENTS.md](AGENTS.md): instructions for AI agents ([CLAUDE.md](CLAUDE.md) links to it)
- [skills/task-log-manage](skills/task-log-manage/SKILL.md): how tasks and logs are kept
