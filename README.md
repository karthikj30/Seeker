Seeker (Flask + SQLite)

Setup (Windows PowerShell)

```powershell
python -m venv .venv
. .venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app.py
```

Open http://127.0.0.1:5000 in your browser.

Data is stored in `seeker.db` in the project root.

Email verification

Set Gmail app password env vars before running:

```powershell
$env:SEEKER_SMTP_USER="seekernetworkofficial@gmail.com"
$env:SEEKER_SMTP_PASS="<your-gmail-app-password>"
```

On signup we email a 6-digit OTP. Users must verify before login.

<!-- ARCH-OVERVIEW:START -->
## 🏗️ Architecture at a Glance

A small job portal where companies post jobs and job seekers apply, built with Flask and SQLite. It runs locally (see setup above).

### Architecture diagram

```mermaid
flowchart LR
    JS["Job seeker"] --> UI
    CO["Company"] --> UI
    UI["Jinja templates<br/>auth · profile · company · job · payment · verify"] --> APP["Flask app (app.py)"]
    APP --> DB[("SQLite seeker.db<br/>users · jobs · applications")]
    APP --> OTP["Email OTP<br/>smtplib + Gmail SMTP (TLS)"]
    APP --> SEC["Werkzeug password hashing<br/>session login"]
```

### Basic workflow

1. A user signs up. A **6-digit OTP** is emailed, and the account must be verified before login.
2. Passwords are stored as salted hashes. Sessions keep the user signed in.
3. **Companies** create job posts from the company page.
4. **Job seekers** browse jobs, open a job and apply. A demo payment step confirms the application.
5. Everything is stored in a local SQLite database.

### Tech stack

| Layer | Technologies |
|---|---|
| Backend | Python, Flask, Werkzeug, itsdangerous |
| Templates | Jinja2, HTML, CSS, JavaScript |
| Database | SQLite (`sqlite3`) |
| Email | `smtplib` over SSL/TLS (Gmail app password) |

### Algorithms

| Technique | Purpose |
|---|---|
| **Random 6-digit OTP with expiry** | Email verification |
| **Salted password hashing** (Werkzeug) | Secure credential storage |

No machine-learning model is used.
<!-- ARCH-OVERVIEW:END -->
