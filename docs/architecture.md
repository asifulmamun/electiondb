# Architecture

## Request flow
1. Browser opens a page, e.g. `index.php`.
2. The page includes `header.php`, which starts the session (login check commented out), loads CSS, then includes `configuration/connection.php` and `configuration/init.php`, then `nav.php` (top menu + logo).
3. `connection.php` downloads a JSON file with the DB settings from a remote URL and defines class `db`, whose constructor opens a `mysqli` connection.
4. On `GET`, the page shows its search form and `body-notice.php` (usage note, credits, visitor counter).
5. On `POST`, the page builds a SQL query from the form fields, runs it, prints the result count in Bangla digits, and renders one table per matching voter.

## Pages and queries
| Page | Search by | WHERE clause |
| --- | --- | --- |
| `index.php` | NID or own name | `nid LIKE %x% OR name LIKE %x%` |
| `dob.php` | name + date of birth | `dob LIKE %d% AND name LIKE %n%` |
| `father-own.php` | father + own name | `father LIKE %f% AND name LIKE %n%` |
| `father.php` | father's name | `father LIKE %x%` |
| `mother.php` | mother's name | `mother LIKE %x%` |
| `father-mother.php` | father + mother | `father LIKE %f% AND mother LIKE %m%` |
| `sl-number.php` | serial + ward | `sl_no = s AND ward_no = w` |

## Database
One MySQL table, `voter_lists` (utf8). No schema is committed; these columns are used by the code:

| Column | Meaning |
| --- | --- |
| `name` | Voter name (Bangla) |
| `father` | Father's name |
| `mother` | Mother's name |
| `sl_no` | Voter serial number |
| `nid` | National ID number |
| `center` | Polling centre |
| `area` | Area |
| `holding` | Holding (house) number |
| `dob` | Date of birth (text, `dd/mm/yyyy`) |
| `ward_no` | Ward number |

## Configuration
- `configuration/connection.php`: reads `servername`, `dbusername`, `dbpassword`, `dbname` from a remote JSON over HTTP (see analysis item 4).
- `configuration/init.php`: class `nav` with the home and logout links.

## Auth
- `login/index.php`: login form (ID + password) posting to `login/login.php`.
- `login/login.php`: compares with hard-coded values and sets a session flag.
- `login/logout.php`: destroys the session.
- No page checks the flag (the check in `header.php` is commented out).

## External services
Google Fonts, cdnjs (Font Awesome), Facebook page plugin iframe, Web-Stat visitor counter, and the old host for the logo and DB settings.
