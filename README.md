<div align="center">

<h1>🎁 Secret Santa Hackathon</h1>

**Gift-exchange prototype from the Cyber Garden hackathon**

A FastAPI service with a PostgreSQL schema for users and Secret Santa pairs, a gift-suggestion call to an external prompt API, and a Mobirise landing page. The working tree on `main` contains one file — this README. The application code lives in branches that were never merged, and the earlier landing page was deleted from `main` in a cleanup commit.

[![Python](https://img.shields.io/badge/Python-3-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-service-005571?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-schema-336791?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![JWT](https://img.shields.io/badge/auth-JWT%20cookies-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)](https://github.com/IndominusByte/fastapi-jwt-auth)
[![Compose](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![Status](https://img.shields.io/badge/status-hackathon%20prototype-6e7781?style=for-the-badge)](https://github.com/4q4r/Secret-Santa-Hackaton/pulls)

[What This Is](#-what-this-is) · [Branches](#-branch-and-history-map) · [Layout](#-repository-layout) · [Application](#-the-application) · [Security](#-security-findings) · [Status](#-finished-vs-stubbed) · [License](#-license)

</div>

---

## 📑 Table of Contents

- [What This Is](#-what-this-is)
- [Branch and History Map](#-branch-and-history-map)
- [Repository Layout](#-repository-layout)
- [The Application](#-the-application)
- [Running It](#-running-it)
- [Security Findings](#-security-findings)
- [Finished vs Stubbed](#-finished-vs-stubbed)
- [Merge History](#-merge-history)
- [Gaps](#-gaps)
- [License](#-license)

---

## 🧭 What This Is

The repository was produced for the Secret Santa case at the Cyber Garden hackathon. The case asks for a gift-exchange flow: participants register with a wish profile, the system pairs senders with recipients, and it suggests gifts inside a budget.

What survives on `main` is a 942-byte README carrying the team name and six technology badges. Everything else — the FastAPI service, the PostgreSQL controller, the recommendation call, the Mobirise landing page, a login/signup screen template — exists only in the git history and in branches. Nobody can clone this repository and run the product, because the product is not on the default branch.

GitHub reports the repository at 31,601 KB. That number covers every branch and every deleted blob; the working tree is one file, and the largest tree ever committed to `main` was 65 files totalling 4.75 MB, dominated by landing-page images.

## 🗺️ Branch and History Map

```mermaid
flowchart TB
    H["main history<br/>Flaskmain.py + Mobirise landing + login screen"]
    M["main now<br/>README.md only, 942 B"]

    L["Landing branch<br/>Mobirise pages"]
    F["Fastapi branch<br/>main.py, classes/, functions/"]
    R["RecSystem branch<br/>gift suggestion"]

    H -->|"PR #1, #2 merged"| L
    R -->|"PR #5 merged into Fastapi"| F
    H -->|"'main cleaning', 2023-12-22"| M
    F -->|"PR #3 and #6 still open"| M
```

The cleanup commit is the pivot: it removed the application and the landing page from `main` without merging the FastAPI work. The two open FastAPI pull requests therefore target a branch, not the default one, and have stayed open since December 2023.

## 📂 Repository Layout

```text
main (current)
└── README.md                      942 B, team blurb and badges

main history (deleted 2023-12-22)
├── Flaskmain.py                   550 B, Flask capture stub on port 8080
├── req.txt                        80 B, captured form submission
└── front/
    ├── MainLand/                  Mobirise landing page
    │   ├── index.html             76.8 KB
    │   ├── project.mobirise       207 KB editor project file
    │   ├── choosepair/            pair-selection page
    │   ├── educator_vers/         second landing variant
    │   └── assets/                4.7 MB of images, fonts, video, JS
    └── log-in-sign-up-screen-animation/
        ├── index.html             static login/signup demo
        ├── css/, js/              template assets
        └── license.txt            template license

Fastapi branch (unmerged)
├── main.py                        7.2 KB FastAPI app, nine routes
├── classes/                       Pydantic models, JWT settings
├── functions/                     db.py, logger.py, suggest_gift.py
├── Docker-compose.yaml            Postgres service with default credentials
├── requirements.txt               101 B, seven pins from 2020
├── test/                          static HTML/CSS page, not a test suite
├── __pycache__/                   committed bytecode
└── front/                         duplicate of the landing tree

RecSystem branch (merged into Fastapi)
└── suggest_gift.py                external gift-suggestion call
```

## 🧩 The Application

The FastAPI app declares nine routes; the PostgreSQL controller creates two tables at import time.

| Route | Method | Behaviour as written |
| :-- | :-- | :-- |
| `/register` | POST | Inserts a user, sets access and refresh cookies |
| `/login` | POST | Compares email and password, sets cookies |
| `/refresh` | POST | Issues a new access token from the refresh cookie |
| `/logout` | POST | Clears the JWT cookies |
| `/protected` | GET | Sample authenticated route |
| `/active` | POST | Reports whether the cookie session is valid |
| `/suggest` | POST | Reads the caller's preferences and budget, calls the suggestion API |
| `/delete` | DELETE | Deletes the caller's account row |
| `/auth_print` | GET | Serves a static HTML page from a Windows path |

The schema holds a `users` table (email, password, name, gift preferences, budget, address, gender, student flag) and a `gifts` table with unique `recipient` and `sender` columns. No code reads or writes `gifts`: the pairing step exists as a table definition only.

## 🚀 Running It

Nothing on `main` is runnable. The service has to come from the `Fastapi` branch, which ships a `requirements.txt` with hard pins from 2020: `fastapi==0.61.2`, `fastapi_jwt_auth==0.5.0`, `pydantic==1.7.2`, `uvicorn==0.11.8`, `httpx==0.16.1`, plus unpinned `psycopg2` and `loguru`. Those releases predate current Python versions, so expect to resolve compatible wheels by hand.

```bash
git clone --branch Fastapi https://github.com/4q4r/Secret-Santa-Hackaton.git
cd Secret-Santa-Hackaton
pip install -r requirements.txt     # 2020-era pins
docker compose up -d database       # Postgres 5432, credentials postgres/postgres
uvicorn main:app --reload           # imports the app and creates its tables
```

The database tables are created by the application at import time, so the first start expects a reachable PostgreSQL instance. This runbook was assembled from the committed files and was not executed against the branch.

## 🔐 Security Findings

These are present in the repository's history and branches. They are documented because the repository is public and the artefacts are reachable; none of them is a production deployment.

- **Hardcoded third-party API token.** `functions/suggest_gift.py` on the `Fastapi` branch authenticates to an external prompt API with a literal bearer token committed in the source. Treat that token as compromised and revoke it.
- **Plaintext passwords.** `/login` compares the submitted password against the stored `password` column in SQL; nothing hashes or salts it. `/register` stores the plaintext value.
- **SQL injection.** Login, registration and account deletion build statements by string interpolation of user input, and the database helper executes whatever string it receives.
- **Passwords in logs.** The database helper logs every executed statement at debug level, which writes the login query — with the submitted password — into the log.
- **Default JWT secret and weakened cookie policy.** The settings model ships `authjwt_secret_key = "secret"` and disables CSRF protection for cookie-stored tokens.
- **Committed credential capture.** The history contains `req.txt`, a log written by the Flask stub, holding a captured login form submission with an email address and a password field value. It is still in git history.
- **Debug server on all interfaces.** The Flask stub binds `0.0.0.0` with `debug=True` and writes the captured payload to an absolute local path.
- **Windows-only path handling.** `/auth_print` opens a file using backslash separators, which fails on any non-Windows host.
- **Committed bytecode.** `__pycache__` directories with `.pyc` files are tracked on the `Fastapi` branch.
- **Default database credentials.** The Compose file runs PostgreSQL with `postgres`/`postgres`.

## 📊 Finished vs Stubbed

| Piece | State |
| :-- | :-- |
| FastAPI service | Written: registration, login, JWT cookies, refresh, logout, delete |
| PostgreSQL layer | Written: connection controller plus `users` and `gifts` schemas |
| Secret Santa pairing | Stubbed: table exists, no assignment or shuffle code |
| Gift suggestion | Written as a single external API call; passes the raw query result instead of a string |
| Landing page | Merged, then deleted from `main`; only reachable through history and branches |
| Login/signup screen | Static template, never wired to the API |
| Tests and CI | Absent; `test/` holds a static page, not a suite |

## 🧾 Merge History

Eleven commits, all between 2023-12-19 and 2023-12-23. The landing page entered through pull requests #1 and #2; the recommendation branch was merged into the FastAPI branch as #5; the FastAPI branch itself was opened against `main` as #3 and against the landing branch as #6. Both remain open. A "main cleaning" commit then removed the application from the default branch, and the README was created afterwards.

## ⚠️ Gaps

- **No code on the default branch.** A visitor sees a badge-only README; the implementation is two clicks away in branches that nobody merged.
- **2020-era pins.** `fastapi==0.61.2`, `pydantic==1.7.2`, `uvicorn==0.11.8`, `httpx==0.16.1`, with no lockfile; these predate current Python versions and are unlikely to install cleanly today.
- **No license.** The login template carries its own third-party `license.txt`; the project itself has none.
- **No tests, no CI, no service image.** Compose starts PostgreSQL only, and `test/` is a static page.
- **Type mismatch in the suggestion path.** `/suggest` passes a list of rows to a function that expects a preference string, so the external call receives the wrong shape.
- **Duplicate assets.** The landing tree is committed twice, once on `main`'s history and once on the FastAPI branch, which is where most of the 31,601 KB comes from.

## 📄 License

No license file, no license header, no grant. With no license, the default is all rights reserved: the code may be viewed and forked inside GitHub's terms, but no permission is granted to copy, modify, distribute or use it. The `front/log-in-sign-up-screen-animation/` directory carries its own third-party template license, which applies only to that template.
