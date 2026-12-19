# Structure

```
electiondb/
├── README.md                  Project overview and run steps
├── AGENTS.md                  Agent instructions (main)
├── CLAUDE.md                  Link to AGENTS.md
├── index.php                  Search by NID or own name (home)
├── dob.php                    Search by name + date of birth
├── father-own.php             Search by father's + own name
├── father.php                 Search by father's name
├── mother.php                 Search by mother's name
├── father-mother.php          Search by father's + mother's name
├── sl-number.php              Search by voter serial + ward number
├── header.php                 HTML head, session start, includes config and nav
├── nav.php                    Top menu (Bangla labels), menu JS, logo
├── body-notice.php            Default content: usage note, credits, visitor counter
├── configuration/
│   ├── connection.php         Loads DB settings from a remote JSON; class db (mysqli)
│   └── init.php               class nav (home and logout links)
├── login/
│   ├── index.php              Login form (inline CSS)
│   ├── login.php              Checks ID/password, sets session flag
│   └── logout.php             Ends session
├── assets/
│   ├── css/bootstrap.min.css  Bootstrap 3
│   ├── css/style.css          Site styles (table, notices, top nav)
│   └── img/esc.jpg            Election Commission logo
├── docs/
│   ├── README.md              Docs index
│   ├── analysis.md            Analysis and known problems
│   ├── architecture.md        Flow, table, config, auth
│   ├── structure.md           This file
│   ├── tasks/index.md         Tasks (empty)
│   ├── plans/index.md         Plans (empty)
│   └── logs/                  Work logs (do not read unless needed)
└── skills/
    └── task-log-manage/SKILL.md   How to manage tasks and logs
```
