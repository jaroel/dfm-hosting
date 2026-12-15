# Umami Self-Hosting Plan

Self-host Umami on `web1.jaroel.nl`, track all public websites, and serve the
dashboard, links, pixels, shares, API, and MCP from `umami.jaroel.nl`. Public
sites collect through first-party `/p/25a9dba42e0f/...` paths proxied by nginx.

## Decisions

- Analytics app hostname: `umami.jaroel.nl`
- DNS: A `213.199.49.98`, AAAA `2a02:c206:2172:9922::1` (same as web1)
- Umami `3.5.1` (GHCR tag `3.5.1`) + PostgreSQL `18-alpine` (`pg-db`), pinned.
  No auto-update.
- Public app host: login, dashboard, links, pixels, shares, API, and MCP.
- First-party collection on every public site. Public prefix is
  `sha256("umami")[:12]`; no `umami` or `script.js` in public URLs:
  - `/p/25a9dba42e0f/t.js` → Umami `/script.js`
  - `/p/25a9dba42e0f/api/send` → Umami `/api/send`
  - `/p/25a9dba42e0f/r.js` → Umami `/recorder.js`
  - `/p/25a9dba42e0f/api/record` → Umami `/api/record`
  - `/p/25a9dba42e0f/api/websites/<website-id>/recorder` → same Umami path
- Track 3 web properties: `www.dinxperfm.nl`, `www.jaroel.nl`, `www.sbdg.eu`.
- Redirect-only hosts: `dinxperfm.nl`, `jaroel.nl`, `roelbruggink.nl`,
  `www.roelbruggink.nl`, `sbdg.eu`; no separate tracking.
- `stream.dinxperfm.nl` is audio, excluded.
- Enable all self-hosted features: pageviews, events, sessions, funnels, goals,
  journeys, retention, UTM, revenue, attribution, breakdowns, insights, boards,
  shares, teams, annotations, segments, cohorts, replays, heatmaps, performance,
  errors, links, pixels, API, and MCP.
- Cloud-only features remain unavailable: email reports, Google Search Console,
  Google Ads, notifications, and billing/white-label.

First-party collection avoids uBlock hostname rules and the previous
`/umami/...` path rule, and makes tracker/collector requests same-origin.
Residual risk: a generic filter matching this exact opaque path could still
block. If that happens, rotate the prefix in nginx and site snippets only; Umami
stays unchanged.

Never proxy broad `/p/25a9dba42e0f/`. Exact collection paths only, so
dashboard/login stays only on `umami.jaroel.nl`. Do not cache these routes;
strip `Cookie` and `Authorization`; overwrite `X-Real-IP` and `X-Forwarded-For`.

## Current state

Infrastructure applied on `web1` on 2026-12-15: DNS, certificate, `pg-db`
(PostgreSQL 18.7), Umami `3.5.1` on `127.0.0.1:3004`, nginx HTTPS, and tested
daily backup timer. Three websites exist with correct canonical domains.

SBDG framing policy is deployed: `frame-ancestors 'self'
https://umami.jaroel.nl`, no `X-Frame-Options`; admin remains non-frameable.

Jaroel is deployed with opaque first-party paths (`/p/25a9dba42e0f/t.js` and
`/p/25a9dba42e0f/r.js`) via live nginx include; old `/umami/` paths return 404.
Pending:

- Add tracker/recorder scripts to SBDG and DinxperFM.
- Verify with uBlock Lite enabled in Firefox/Safari.
- Enable Replays/Heatmaps per website; they are currently disabled.
- Add Umami section to `RUNBOOK.md` and README.
- Offsite backup copy + restore test, full feature verification, custom
  events/goals/funnels/revenue instrumentation, privacy/consent review.

## Service layout

- Podman networks:
  - `pg-db.network` (NetworkName `pg-db`): `pg-db` + `umami`; add `sbdgsite`
    only when SBDG moves to PostgreSQL.
  - `umami.network` (NetworkName `umami`): `umami` + `jaroelsite` + `dfmsite` +
    `sbdgsite` for collector HTTP over `http://umami:3000`.
  - `sbdg.network`: `sbdgsite` + `sbdgredis` only.
  - Jaroel and DinxperFM must never join `pg-db.network`; `pg-db` has no
    published host port.
- `pg-db`: PostgreSQL 18, internal only, volume `/srv/containers/pg-db/data`
  mounted at `/var/lib/postgresql` (PostgreSQL 18 image layout). Named
  generically so the SBDG site (`www.sbdg.eu`) can move onto the same instance
  later with separate database/role.
- `umami`: port `127.0.0.1:3004:3000`; connects to `pg-db:5432`.
- Secrets on host only: `/etc/umami.env`, `/etc/pg-db.env`, mode `0600`.
- Umami env: `DATABASE_URL`, `APP_SECRET`, `TWO_FACTOR_ENCRYPTION_KEY`,
  `CLIENT_IP_HEADER=X-Real-IP`, `DISABLE_TELEMETRY=1`, `DISABLE_UPDATES=1`,
  `MCP_ENABLED=1`, `ENABLE_TEST_CONSOLE=1`.
- Do not set `PRIVATE_MODE`: it disables favicons and automatic Open Graph lookup
  for link previews.
- Redis is not required.
- `umami.jaroel.nl`: nginx proxy all paths to `127.0.0.1:3004`; HTTP-to-HTTPS,
  HTTP/2, HTTP/3; `proxy_buffering off` and 1h read timeout for MCP.
- Shared nginx snippet `/etc/nginx-conf/umami-locations.conf`, included in each
  site's TLS server block (`www.dinxperfm.nl`, `www.jaroel.nl`, `www.sbdg.eu`).
  Contains exact collection locations + limited recorder-config regex; sets
  `Host umami.jaroel.nl`, strips cookies/auth, sets real IP headers, and
  `proxy_cache off`.
- Nginx overwrites `X-Real-IP` and `X-Forwarded-For`; do not append
  client-supplied chains.
- New certificate lineage: `/etc/letsencrypt/live/umami.jaroel.nl/`.
  Existing certbot renewal timer covers it.

## Rollout order

1. Add DNS A/AAAA records; verify resolution for `umami.jaroel.nl`.
2. Add an HTTP-only nginx block with ACME webroot. Test and reload.
3. Issue certificate for `umami.jaroel.nl` via certbot webroot. Fix permissions on
   `live` and `archive`.
4. Create env files and data directories. Generate `APP_SECRET` and
   `TWO_FACTOR_ENCRYPTION_KEY` with `openssl rand -hex 32`; generate DB password
   as URL-safe hex.
5. Start `pg-db`, then Umami. Umami runs migrations on container start. Check
   `/api/heartbeat`.
6. Add full HTTPS nginx block and upstream. Test and reload.
7. Log in at `https://umami.jaroel.nl`; replace the default `admin` password and
   enable 2FA. Create the 3 websites with the canonical domains above; record
   UUIDs.
8. Enable Replays and Heatmaps per website in Umami settings. Keep default sample
   rate first. Choose masking level per site (`strict` or `moderate`).
9. Deploy first-party nginx collection snippet on all 3 sites; verify routes.
10. Add scripts to each site's public base layout using
    `/p/25a9dba42e0f/...`, not CMS admin.
11. Codify final units/config in `cloud-init.yaml` and add an Umami section to
    `RUNBOOK.md` and README. Cloud-init creates dirs/units/nginx config; cert,
    secrets, and site UUIDs stay manual. Do not enable `pg-db`, Umami, or backup
    units on fresh boot until env exists.

## Site scripts

Tracker: production pages only, one UUID and canonical domain per site.
Same-origin paths.

```html
<script defer
  src="/p/25a9dba42e0f/t.js"
  data-website-id="<uuid>"
  data-domains="www.dinxperfm.nl"
  data-performance="true"
  data-errors="true"
  data-exclude-hash="true"></script>
```

Recorder: production pages only, same website ID, loaded alongside the tracker.

```html
<script defer
  src="/p/25a9dba42e0f/r.js"
  data-website-id="<uuid>"></script>
```

Important:

- Tracker derives `/p/25a9dba42e0f/api/send` from `/p/25a9dba42e0f/t.js`;
  recorder derives `/p/25a9dba42e0f/api/record` and
  `/p/25a9dba42e0f/api/websites/<uuid>/recorder`. No `data-host-url`.
- Do **not** set `data-exclude-search="true"` on tracker: it strips query before
  sending and breaks UTM/click-ID tracking. If URLs can contain sensitive query
  values, scrub only those with `data-before-send`.
- Recorder does not support `data-domains`; it has no hostname guard. Gate the
  recorder snippet server-side so staging, local, and admin pages never load it.
- Custom events, goals, funnels, revenue, and attribution conversions still need
  per-site tracking calls and dashboard configuration. Script tags alone enable
  automatic pageviews, performance, errors, replays, and heatmaps.
- Links and pixels use `https://umami.jaroel.nl/q/<slug>` and `/p/<slug>`.

## Privacy and security

- `umami.jaroel.nl` is public because pixels, links, shares, API, and MCP need
  stable public URLs. Protect admin with strong password and 2FA; back up
  `TWO_FACTOR_ENCRYPTION_KEY` and `APP_SECRET` separately from the database.
- Replays capture DOM and session data. Default masking is `moderate`; use
  `strict` or block selectors for sensitive pages. Never record admin or
  logged-in pages.
- Replays are retained for 30 days and grow database/backup size. Start with the
  default 15% sample rate.
- Replays and heatmaps require privacy-policy/consent review; cookieless
  pageviews do not cover session recordings.
- Heatmap previews embed site pages in an iframe. SBDG allows
  `frame-ancestors 'self' https://umami.jaroel.nl` and has no XFO.
  `www.dinxperfm.nl` and `www.jaroel.nl` currently have no CSP/X-Frame-Options;
  if CSP is added later, allow
  `frame-ancestors 'self' https://umami.jaroel.nl`.
- Scripts/collector are now first-party; if sites add CSP later, `script-src
  'self'` and `connect-src 'self'` cover tracking. Heatmap embedding still needs
  `frame-ancestors 'self' https://umami.jaroel.nl`.

## Verify

- `curl -fsS https://umami.jaroel.nl/api/heartbeat`; HTTP redirects; TLS valid;
  renew dry-run passes.
- On each site: `/p/25a9dba42e0f/t.js`, `/p/25a9dba42e0f/api/send`,
  `/p/25a9dba42e0f/r.js`, `/p/25a9dba42e0f/api/record`, and recorder config
  return successfully; no request goes to `umami.jaroel.nl` from the page.
- With uBlock Lite enabled in Firefox/Safari: tracker loads, pageview appears.
- `/umami/...`, broad `/p/25a9dba42e0f/`, and `/p/25a9dba42e0f/login` on a
  public site do not expose Umami app.
- Confirm performance metrics, JS errors, replays, and heatmaps appear.
- Confirm links, pixels, shared boards, API key, and MCP endpoint work.
- Dashboard records public visitor IP/location, not loopback.
- Local/staging/admin pages send nothing, including no recorder traffic.
- Test a UTM-tagged URL and confirm attribution is populated.

## Operations

- Backups: daily `pg_dump` timer for the Umami database in `pg-db`, gzip,
  14-day rotation. Copy offsite separately and test restore. Replays increase
  dump size. Add `sbdg` dump when it moves to `pg-db`.
- Upgrades: dump first, bump pinned tags, pull/recreate. No `AutoUpdate`:
  migrations run on app start; rollback after migration may need DB restore.
- Rollback: remove site scripts; remove nginx include and reload; stop/disable
  units. DB volume remains.
