# Architecture

`web1.jaroel.nl` is a single Fedora VM running nginx plus rootful Podman
containers managed by Quadlet. `cloud-init.yaml` is the desired first-boot state;
live changes are applied manually and copied back into that file.

## Sites and services

| Service | Container | Stack | Port | Networks |
|---|---|---|---|---|
| nginx | `systemd-nginx` | nginx (host network) | 80/443 | host |
| DinxperFM | `systemd-dfmsite` | Solid 2 SSR, Bun | `127.0.0.1:3001` | `umami` |
| jaroel.nl | `systemd-jaroelsite` | Solid 2 SSR, Bun | `127.0.0.1:3002` | `umami` |
| SBDG | `systemd-sbdgsite` | Django 6 / Wagtail, Gunicorn | `127.0.0.1:3003` | `umami`, `pg-db` |
| Umami | `umami` | Umami 3.5.1 (Next.js) | `127.0.0.1:3004` | `umami`, `pg-db` |
| PostgreSQL 18 | `pg-db` | `postgres:18-alpine` | internal `5432` | `pg-db` |

Public hostnames:

- `www.dinxperfm.nl` (apex redirects to www)
- `www.jaroel.nl` (apex and `roelbruggink.nl` redirect here)
- `www.sbdg.eu` (apex redirects to www)
- `umami.jaroel.nl` (Umami dashboard, API, links, pixels, shares, MCP)
- `stream.dinxperfm.nl` (audio proxy, not a tracked website)

## Networks

| Network | Podman name | Members | Purpose |
|---|---|---|---|
| `pg-db.network` | `pg-db` | `pg-db`, `umami`, `sbdgsite` | PostgreSQL access only |
| `umami.network` | `umami` | `umami`, `jaroelsite`, `dfmsite`, `sbdgsite` | app → `http://umami:3000` pageviews |

Rules:

- `jaroelsite` and `dfmsite` must never join `pg-db.network`; they only need
  Umami HTTP. `pg-db` publishes no host port.
- `umami` is dual-homed: accepts pageviews on `umami`, talks to Postgres on
  `pg-db`.
- `sbdgsite` is on both networks (Postgres and pageviews).
- Redis was removed; `sbdg.network` and `sbdgredis` are gone.

## PostgreSQL (`pg-db`)

- Image: `postgres:18-alpine`, pinned; no auto-update.
- Data: `/srv/containers/pg-db/data` mounted at `/var/lib/postgresql`
  (PostgreSQL 18 image layout). `TZ=UTC`.
- Fresh init creates superuser `postgres` using `POSTGRES_PASSWORD` from
  `/etc/pg-db.env`. No `POSTGRES_USER`/`POSTGRES_DB` override.
- Application roles are regular users; passwords live only in app env files.
  Bootstrap scripts read the password from that file and create role + database:
  - `/usr/local/bin/pg-bootstrap-umami` ← `/etc/umami.env`
  - `/usr/local/bin/pg-bootstrap-sbdg` ← `/etc/sbdgsite.env`

Databases / roles:

| Database | Owner | Env file |
|---|---|---|
| `umami` | `umami` (regular) | `/etc/umami.env` (`DATABASE_URL`) |
| `sbdg` | `sbdg` (regular) | `/etc/sbdgsite.env` (`DATABASE_URL`) |

`umami_bootstrap` is PostgreSQL's original bootstrap superuser renamed because
PostgreSQL refuses to demote it; it has no password and is unused. Admin work
uses `postgres` via local socket or its password in `/etc/pg-db.env`.

No connection pooler and no Django connection pool. SBDG runs Gunicorn
`workers=2`, `threads=2` (gthread), `CONN_MAX_AGE=60`, so at most 4 persistent
connections.

## Umami / analytics

- Public app host: `https://umami.jaroel.nl` (dashboard/login/API/MCP/links/
  pixels/shares). Admin login uses strong password + 2FA.
- Container connects to `pg-db:5432`; pinned `umami:3.5.1`; no auto-update.
- Env: `/etc/umami.env` contains `DATABASE_URL`, `APP_SECRET`,
  `TWO_FACTOR_ENCRYPTION_KEY`. Unit sets `CLIENT_IP_HEADER=X-Real-IP`,
  `DISABLE_TELEMETRY=1`, `DISABLE_UPDATES=1`, `MCP_ENABLED=1`,
  `ENABLE_TEST_CONSOLE=1`. `PRIVATE_MODE` is not set (keeps favicons/link
  previews).
- First-party nginx collection routes are defined in
  `/etc/nginx-conf/umami-locations.conf`, included in each site TLS block.
  Public prefix is opaque (`sha256("umami")[:12]`): `/p/25a9dba42e0f/...` → Umami
  collector. Exact collection paths only; cookies/auth stripped; proxy cache off;
  real IP headers overwritten. Never proxy the whole prefix (dashboard must stay
  on `umami.jaroel.nl`).
- Current sites use **server-side pageviews only**, not the browser tracker:
  - Jaroel/DinxperFM: `server.bun.ts` posts on successful HTML `GET` 200 to
    internal `http://umami:3000/api/send`, forwarding visitor `User-Agent` and
    `X-Real-IP`, path only.
  - SBDG: `ServerPageviewMiddleware` queues one pageview for public Wagtail pages
    (`wagtail_serve`, HTML 200) to the same internal endpoint.
  - No client tracker/recorder scripts are loaded; uBlock and similar do not
    affect pageview counting. No performance/errors/replays/heatmaps are
    collected.
- Website IDs: Jaroel `0b36fb62-719b-4f65-8474-7101c71d0ea0`, DinxperFM
  `79a249ec-dc93-44d7-ae24-39f8f955c0af`, SBDG
  `773672fc-123f-4f8f-aa50-273e091bcd07`.

Privacy posture: server-side only, no cookies/client storage, no consent banner
triggered by terminal access. Visitor IP/UA are still personal data sent to
self-hosted Umami → privacy notice + legitimate-interest assessment/retention
still apply. Replays/heatmaps and link/pixel tracking are not enabled.

## SBDG specifics

- Database `sbdg` on `pg-db`, role `sbdg`, password only in
  `/etc/sbdgsite.env`; production parses `DATABASE_URL`. Dev/tests use SQLite.
- `django.contrib.postgres` enabled for Wagtail Postgres search backend.
- Sessions: database-backed (`django_session`). Cache: Postgres
  `DatabaseCache` in table `django_cache` (created idempotently by
  `createcachetable` in `deploy.sh`). Redis removed.
- Media and legacy SQLite files stay on `/srv/containers/sbdgsite/{media,db}`.
  The old `db.sqlite3` is kept for rollback/archive only; `/srv/containers/sbdgredis`
  is unused.
- CSP framing: `frame-ancestors 'none'` globally; public Wagtail pages allow
  `'self' https://umami.jaroel.nl`. No `X-Frame-Options`.
- Pageviews: server-side middleware only; no browser scripts.

## Backups

Local systemd timers, daily, `14`-day retention, files mode `0600` in `0700`
directories:

| Timer | Script | Output |
|---|---|---|
| `umami-backup.timer` | `/usr/local/bin/umami-backup` | `/var/backups/umami/umami-YYYY-MM-DD.sql.gz` |
| `sbdg-backup.timer` | `/usr/local/bin/sbdg-backup` | `/var/backups/sbdg/sbdg-db-YYYY-MM-DD.sql.gz` + `sbdg-media-YYYY-MM-DD.tar.gz` |

- Umami/SBDG DB dumps use `pg_dump` via `podman exec pg-db` (local socket, no
  password in args). Media is tarred from host.
- No offsite copy yet. Secrets are not in these backups; back up `/etc/umami.env`,
  `/etc/pg-db.env`, `/etc/sbdgsite.env` separately offline.
- Legacy SQLite dump files `sbdg-db-*.sqlite3.gz` remain until retention ages them
  out.

## Known gaps

- Offsite backup copy and scheduled restore rehearsal.
- Umami replay/heatmap/performance/error features remain disabled; client-side
  tracking would reintroduce ePrivacy consent requirements.
- Custom events/goals/funnels/revenue in Umami require app instrumentation.
- Image tags are `latest`; rollback relies on image digests.
- `cloud-init.yaml` first-boot still requires manual DNS/cert/secrets/bootstrap,
  like the rest of the host.
