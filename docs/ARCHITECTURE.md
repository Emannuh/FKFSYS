# FKF Meru League System Architecture

A server-rendered Django application that runs the FKF Meru league: team registration paid through M-Pesa, squads, fixtures, digital referee reports, suspensions, league tables and tournaments.

---

## System overview

```mermaid
flowchart LR
    subgraph Users
        PUB["Public visitors<br/>fixtures, results, tables"]
        TM["Team officials<br/>registration, squads, kits"]
        REF["Referees<br/>match reports"]
        ADM["League admins"]
    end

    PUB --> RP["Reverse proxy<br/>TLS, X-Forwarded-Proto"]
    TM --> RP
    REF --> RP
    ADM --> RP
    RP --> DJ["Django 5.2<br/>fkf_league"]
    DJ --> DB[("SQLite<br/>IMMEDIATE transactions")]
    DJ --> MEDIA[("Media files<br/>MEDIA_ROOT")]
    DJ --> SMTP["SMTP email"]
    DJ --> DAR["Safaricom Daraja<br/>STK Push + status query"]
    DAR -. "callback with URL token<br/>IP allow-list" .-> DJ
```

## Application layer

| App | Responsibility |
|---|---|
| `frontend` | Public pages and site navigation |
| `teams` | Team registration, players, squads, kits, admin player management |
| `payments` | Daraja client, registration payments, callback and status settlement |
| `matches` | Fixtures, results, `LeagueTable` (recalculated by signal), `Suspension` |
| `referees` | Referee accounts and approval, appointments, pre-match forms, `MatchReport` |
| `tournaments` | Cup and tournament formats, group standings |
| `admin_dashboard` | Admin views and activity logging |

```mermaid
flowchart TB
    REQ["HTTP request"] --> MW["Middleware<br/>security, sessions, CSRF, auth,<br/>RefereeApprovalCheck, ActivityLogging"]
    MW --> URLS["fkf_league/urls.py"]
    URLS --> FE["/ frontend"]
    URLS --> T["/teams/"]
    URLS --> P["/payments/"]
    URLS --> M["/matches/"]
    URLS --> R["/referees/"]
    URLS --> TO["/tournaments/"]
    URLS --> AD["/admin-dashboard/ and /dashboard/"]
    R -- "result recorded" --> M
    M -- "signal recalculates" --> LT["League table"]
    AD --> SUS["Suspensions"]
```

## Registration payment flow

Payments can only be completed by data that Safaricom sends server-to-server. Nothing from the browser can mark a payment as paid.

```mermaid
sequenceDiagram
    autonumber
    actor T as Team official
    participant W as Django
    participant D as Daraja
    participant Ph as Phone

    T->>W: /payments/pay/team_id/
    W->>W: Create pending Payment
    W->>D: STK Push request
    D->>Ph: PIN prompt
    Ph->>D: PIN entered
    D-->>W: POST /payments/callback/token/
    W->>W: Check URL token, allowed IP, matching pending Payment
    W->>D: STK status query to confirm
    W->>W: Row lock, settle only if still pending
    T->>W: Poll /payments/status/payment_id/
    W-->>T: Completed, team registration unlocked
```

**Settlement rules** (`payments/services.py`)

- A payment is completed only from the Daraja callback (valid URL token, matched to a pending payment, confirmed by the status query) or from the status query alone.
- Settlement is idempotent: only `pending` payments transition, under a row lock, so duplicate callbacks or polls cannot apply twice.
- Callbacks can be restricted to Safaricom's addresses with `MPESA_CALLBACK_ALLOWED_IPS`.

## Match day flow

```mermaid
flowchart LR
    FX["Fixture"] --> PM["Pre-match meeting form<br/>league admin, then referee manager approval"]
    FX --> SQ["Matchday squads"]
    SQ --> LU["Lineup pre-filled<br/>into match report"]
    PM --> PL["Match played"]
    LU --> PL
    PL --> RR["Referee match report<br/>draft, submitted"]
    RR --> AP["Approved or rejected"]
    PL --> RES["Result recorded<br/>match completed"]
    RES --> SIG["post_save signal"]
    SIG --> LT["League table recalculated<br/>from results, row-locked"]
    AP --> SUS["Admins apply suspensions<br/>player flagged"]
```

League standings are always derived from completed results (`matches/services.py`), never incremented by hand, so resubmitting a result cannot double-count it.

## Security controls

| Control | Implementation |
|---|---|
| Transport | `SECURE_SSL_REDIRECT`, HSTS for one year including subdomains, proxy SSL header in production |
| Headers | `nosniff`, same-origin referrer and cross-origin-opener policies, clickjacking protection |
| Access | Django auth, login-required dashboards, referee approval middleware |
| Audit | Activity logging middleware |
| Payments | Server-to-server settlement only, URL token, IP allow-list, row-locked idempotent updates |
| Config | All secrets from environment variables (`.env.example`), never committed |

## Deployment and CI/CD

The app is a standard WSGI Django project (`fkf_league/wsgi.py`) designed to sit behind a TLS-terminating reverse proxy. Static files collect into `staticfiles/`, and media and the SQLite file location are set with `MEDIA_ROOT` and `SQLITE_PATH`.

No CI/CD workflow is configured in this repository yet. The test suites live under each app's `tests/` folder and run with `python manage.py test`.
