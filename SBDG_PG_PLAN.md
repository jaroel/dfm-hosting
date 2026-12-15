# SBDG SQLite → PostgreSQL Migration Plan

## Current state

- `pg-db` is PostgreSQL 18.7 on `pg-db.network` only.
- Roles: `postgres` admin superuser; `umami` regular; `umami_bootstrap` bootstrap
  superuser with null password.
- No `sbdg` role/database yet.
- `sbdgsite` runs SQLite on `sbdg.network` + `umami.network`, with inline
  `SECRET_KEY`/cache env and no `/etc/sbdgsite.env`.
- SBDG server-side pageviews use internal `http://umami:3000`; media and SQLite
  backups exist.
- `sbdgsite` must **not** join `pg-db.network` until cutover.

## Target

- Database: `sbdg` on `pg-db`; regular role `sbdg` owns it.
- Secret file: `/etc/sbdgsite.env` mode `0600`, containing `SECRET_KEY`,
  `DJANGO_CACHES_LOCATION`, and
  `DATABASE_URL=postgresql://sbdg:<hex>@pg-db:5432/sbdg`. Password lives only
  there.
- `sbdgsite` networks after cutover: `sbdg.network` (Redis), `umami.network`
  (pageviews), `pg-db.network` (Postgres).
- `jaroelsite` and `dfmsite` stay on `umami.network` only; no `pg-db` access.
- SQLite DB retained for rollback/archive until Postgres verified and soak period
  passes.

## 1. Provision Postgres

1. Generate URL-safe hex password for `sbdg`.
2. Create `/etc/sbdgsite.env` with existing secrets + `DATABASE_URL`; backup
   existing live values first.
3. As `postgres` over local socket:

   ```sql
   CREATE ROLE sbdg LOGIN NOSUPERUSER NOCREATEDB NOCREATEROLE PASSWORD '<password>';
   CREATE DATABASE sbdg OWNER sbdg;
   ```

4. Add `/usr/local/bin/pg-bootstrap-sbdg`, modeled on `pg-bootstrap-umami`,
   reading password from `/etc/sbdgsite.env`; for fresh builds.
5. Do not join `sbdgsite` to `pg-db.network` yet.

## 2. App changes

1. Add `psycopg[binary]` with `uv add`.
2. `production.py`:
   - Parse `DATABASE_URL` into PostgreSQL backend.
   - `CONN_HEALTH_CHECKS = True`; keep `CONN_MAX_AGE = 60`.
   - SQLite stays for dev/tests/local; only production reads `DATABASE_URL`.
   - SQLite PRAGMAs only in SQLite branch.
3. Update live unit + `cloud-init.yaml`:
   - Replace inline `SECRET_KEY`/cache env with
     `EnvironmentFile=/etc/sbdgsite.env`.
   - Preserve live unit drift and media/db volumes.
   - Add `Network=pg-db.network` only at cutover.
4. `deploy.sh` migration step:
   - Throwaway container uses
     `--network pg-db.network --env-file /etc/sbdgsite.env`.
   - Remove SQLite volume and old `podman exec sbdgsite printenv SECRET_KEY`
     secret extraction.
   - Migrate before replacing old app container remains unchanged.

## 3. Rehearsal

1. Backup SQLite with current `sbdg-backup.service`.
2. Create `sbdg_rehearsal` owned by `sbdg` (via `postgres` admin).
3. Run `manage.py migrate --noinput` against rehearsal.
4. Dump SQLite:

   ```sh
   manage.py dumpdata --natural-foreign --natural-primary \
     --exclude contenttypes --exclude auth.permission --exclude sessions
   ```

5. `loaddata` into rehearsal; reset sequences via `sqlsequencereset`; verify next
   insert works.
6. Test: page tree, all pages, `/cms/login/`, sitemap, robots, search, image
   renditions, documents, redirects, site settings, admin create/edit/delete.
7. Drop rehearsal DB.

## 4. Cutover

Maintenance window; stop SBDG to freeze SQLite.

1. Stop `sbdgsite`.
2. Fresh SQLite backup.
3. On `sbdg` DB: `migrate`, `dumpdata`, `loaddata`, sequence reset.
4. Compare key table counts with SQLite: pages, revisions, images, documents,
   redirects, users, groups, settings, form submissions.
5. Join `sbdgsite` to `pg-db.network` live + cloud-init; install
   `/etc/sbdgsite.env`; switch unit to `EnvironmentFile`; `daemon-reload`.
6. Start `sbdgsite`; verify:
   - `/` and all public pages 200; `/healthz/` hits Postgres.
   - `/cms/login/`, admin edit/create page works; media/renditions;
     sitemap/robots/search.
   - Server-side Umami pageview still recorded (needs `umami.network`).
   - Redis/cache still works (needs `sbdg.network`).
7. Update `/usr/local/bin/sbdg-backup`: DB step becomes
   `podman exec pg-db pg_dump -U sbdg -d sbdg | gzip`; media tar stays. Run/test
   restore into scratch DB; enable timer.
8. Keep old SQLite backups through soak period, then remove old SQLite backup
   branch/volume.

## 5. Verification and rollback

- Verify `jaroelsite`/`dfmsite` still cannot reach `pg-db`; `sbdgsite` can.
- Verify backups gzip/tar, Postgres restore integrity, and timer next run.
- Rollback before new Postgres edits: revert unit to SQLite + previous
  image/config and restart.
- After Postgres writes: rollback to SQLite loses those edits; fix forward or
  reconcile.

## 6. Docs

- Update `RUNBOOK.md`: Postgres role/DB, `/etc/sbdgsite.env`, deploy migrate
  command, backup/restore, network membership.
- Update `cloud-init.yaml` for `EnvironmentFile`, bootstrap script,
  `pg-db.network` at cutover, backup change.
- Fold into planned doc rename/cleanup: analytics/architecture doc vs operational
  RUNBOOK.
