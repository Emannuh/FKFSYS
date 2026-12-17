# FKF Meru League System

League management for FKF Meru: team registration with M-Pesa payments, squads, fixtures, digital referee reports, suspensions, live league tables and tournaments.

## Architecture

```mermaid
flowchart LR
    U["Public · team officials<br/>referees · admins"] --> RP["Reverse proxy<br/>TLS"]
    RP --> DJ["Django 5.2<br/>teams · payments · matches<br/>referees · tournaments"]
    DJ --> DB[("SQLite")]
    DJ --> SMTP["SMTP email"]
    DJ --> DAR["Safaricom Daraja<br/>STK Push"]
    DAR -. "verified callback" .-> DJ
```

Payments are settled only from Safaricom's server-to-server data, idempotently and under a row lock. League tables are recalculated from completed results. See **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)** for the apps, payment sequence, match-day flow and security controls.

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Django 5.2, server-rendered templates |
| UI | Bootstrap 5 via crispy-forms |
| Database | SQLite (immediate-mode transactions) |
| Payments | Safaricom Daraja API (M-Pesa STK Push) |
| Admin tooling | django-import-export, openpyxl |

## Local development

```bash
git clone https://github.com/Emannuh/FKFSYS.git
cd FKFSYS
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env            # set SECRET_KEY and DJANGO_DEBUG=True for local work
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Run the tests with `python manage.py test`.
