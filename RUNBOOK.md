# Runbook

Operational procedures for `web1.jaroel.nl`. Desired config lives in
`cloud-init.yaml`; cloud-init only applies it at first boot, so later changes are
copied to the host by hand. Architecture and service map: [ARCHITECTURE.md](ARCHITECTURE.md).

## Host access and quick checks

```sh
ssh admin@web1.jaroel.nl
hostnamectl
sudo podman ps --format '{{.Names}} {{.Status}} {{.Ports}}'
systemctl --failed
sudo podman exec systemd-nginx nginx -t -c /etc/nginx-conf/nginx.conf
```

Public checks:

```sh
curl -fsS https://umami.jaroel.nl/api/heartbeat
curl -fsS https://www.sbdg.eu/healthz/
for h in www.dinxperfm.nl www.jaroel.nl www.sbdg.eu; do
  curl -sS -o /dev/null -w "$h -> %{http_code}\n" "https://$h/"
done
```

Expected: Umami heartbeat `{"ok":true}`, SBDG `ok`, sites 200.

## Fresh boot / rebuild

`cloud-init.yaml` creates nginx config, Quadlet units, scripts, and data dirs.
Rootful Podman units are generated from `/etc/containers/systemd`. Still manual:

- DNS records and TLS certificates (certbot webroot).
- Host secret files (`/etc/umami.env`, `/etc/pg-db.env`, `/etc/sbdgsite.env`).
- Postgres role/database bootstrap (`pg-bootstrap-umami`, `pg-bootstrap-sbdg`)
  after `pg-db` is running.
- Umami website creation/UUIDs, backups, offsite copies.

Do not enable Umami/DB/backup units before secrets and `pg-db` exist.

## Certificates

```sh
alias certbot='podman run -it --rm --name certbot \
  -v "/etc/letsencrypt:/etc/letsencrypt:z" \
  -v "/var/lib/letsencrypt:/var/lib/letsencrypt:z" \
  -v "/var/www/letsencrypt:/var/www/letsencrypt:z" certbot/certbot'

certbot certonly --webroot -w /var/www/letsencrypt -d www.dinxperfm.nl -d dinxperfm.nl
certbot certonly --webroot -w /var/www/letsencrypt -d www.jaroel.nl -d jaroel.nl -d www.roelbruggink.nl -d roelbruggink.nl
certbot certonly --webroot -w /var/www/letsencrypt -d www.sbdg.eu -d sbdg.eu
certbot certonly --webroot -w /var/www/letsencrypt -d umami.jaroel.nl
sudo chmod -R 755 /etc/letsencrypt/{live,archive}
```

Add the HTTP-only `server` block (ACME webroot) before issuing a new name's first
certificate; nginx cannot reload a 443 block whose cert files don't exist yet.

Renewal: `certbot-renew.timer`. After renewal reload nginx so workers pick up the
new cert:

```sh
sudo podman run --rm -v /etc/letsencrypt:/etc/letsencrypt:z \
  -v /var/lib/letsencrypt:/var/lib/letsencrypt:z \
  -v /var/www/letsencrypt:/var/www/letsencrypt:z \
  certbot/certbot renew --dry-run --non-interactive
sudo systemctl reload nginx
```

## Nginx

Config lives at `/etc/nginx-conf/nginx.conf` (source: `cloud-init.yaml`). The
nginx unit bind-mounts the **directory** `/etc/nginx-conf` and starts with
`-c /etc/nginx-conf/nginx.conf`. Image defaults (`mime.types`, `modules`, etc.)
still come from the image.

Files in `/etc/nginx-conf`:

- `nginx.conf` — sites, TLS, upstreams, HTTP/3, caching.
- `umami-locations.conf` — exact first-party analytics collection routes included
  inside each site TLS block. Never replace with a broad prefix proxy.

To change nginx:

```sh
# edit cloud-init.yaml, render/copy the file to the host
scp rendered-nginx.conf admin@web1.jaroel.nl:/tmp/nginx.conf
ssh admin@web1.jaroel.nl sudo cp /tmp/nginx.conf /etc/nginx-conf/nginx.conf
ssh admin@web1.jaroel.nl 'sudo podman exec systemd-nginx nginx -t -c /etc/nginx-conf/nginx.conf && sudo systemctl reload nginx'
```

`cp` over an existing file keeps its SELinux label/inode. For a **new** file in
`/etc/nginx-conf`, ensure `container_file_t` (or restart nginx so `:z` relabels):

```sh
sudo install -m 0644 /tmp/umami-locations.conf /etc/nginx-conf/umami-locations.conf
sudo chcon -t container_file_t /etc/nginx-conf/umami-locations.conf
```

A bad config aborts `systemctl reload` (pre-flight `nginx -t`); old workers keep
serving. Restart nginx if `listen` lines or container mounts changed:

```sh
sudo systemctl restart nginx
sudo podman exec systemd-nginx nginx -T -c /etc/nginx-conf/nginx.conf | head -20
```

`access_log off` globally. `/static/` is proxied to SBDG (WhiteNoise);
`/media/images/` is served directly from `/srv/containers/sbdgsite/media` with an
immutable one-year cache; other `/media/` paths return 404; documents go through
Wagtail.

### First-party analytics routes

Included exact routes in every public site TLS block:

```text
/p/25a9dba42e0f/t.js                              -> Umami /script.js
/p/25a9dba42e0f/api/send                          -> Umami /api/send
/p/25a9dba42e0f/r.js                              -> Umami /recorder.js
/p/25a9dba42e0f/api/record                        -> Umami /api/record
/p/25a9dba42e0f/api/websites/<uuid>/recorder      -> same Umami path
```

They strip `Cookie`/`Authorization`, set `Host umami.jaroel.nl`, overwrite
`X-Real-IP`/`X-Forwarded-For`, and disable proxy cache. Old `/umami/...` and broad
`/p/25a9dba42e0f/` return 404 (dashboard must stay only on `umami.jaroel.nl`).

If filter lists start blocking that prefix, rotate it in
`umami-locations.conf` and in server-side site code only; Umami unchanged.
Current sites do not load browser tracker/recorder scripts.

### Post-quantum key exchange

`ssl_ecdh_curve` starts with `X25519MLKEM768`; nginx image ships OpenSSL 3.5+.
Verify:

```sh
openssl s_client -connect www.jaroel.nl:443 -servername www.jaroel.nl \
  -groups X25519MLKEM768 </dev/null 2>&1 | grep -E 'Negotiated TLS1.3 group|New,'
openssl s_client -connect www.jaroel.nl:443 -servername www.jaroel.nl \
  -groups X25519 </dev/null 2>&1 | grep 'Peer Temp Key'
```

## Deploying SBDG (`www.sbdg.eu`)

Repo: `sbdg/wagtail` (Django 6.1/Wagtail, Python via `uv`). Single deploy path:

```sh
./deploy.sh            # checks, build, push, migrate, createcachetable, restart, smoke
```

`deploy.sh`:
- builds `sbdgsite:latest` (`linux/amd64`) and loads it with `podman load`;
- runs `manage.py migrate --noinput` and `manage.py createcachetable` in
  throwaway containers with `--network pg-db --env-file /etc/sbdgsite.env`;
- restarts `sbdgsite.service` and runs `scripts/smoke.sh`.

Manual migration/migrate outside deploy (same image/network/env):

```sh
image=$(sudo podman images --format '{{.Repository}}:{{.Tag}}' | grep -m1 'sbdgsite:latest')
sudo podman run --rm --network pg-db --env-file /etc/sbdgsite.env \
  -v /srv/containers/sbdgsite/media:/app/src/media:z \
  "$image" uv run manage.py migrate --noinput
sudo podman run --rm --network pg-db --env-file /etc/sbdgsite.env \
  "$image" uv run manage.py createcachetable
```

`createcachetable` is idempotent; keep it for fresh databases.

Rollback: the old image digest and old SQLite DB remain available until soak
cleanup. Revert `/etc/containers/systemd/sbdgsite.container` (backups are under
`/var/backups/nginx/`), restart, and note that edits made on Postgres after
cutover are not in SQLite. Tagging images by git sha instead of only `latest` is
still a TODO.

SBDG state:
- DB `sbdg` on `pg-db`; role `sbdg`; `/etc/sbdgsite.env` holds `SECRET_KEY` and
  `DATABASE_URL`.
- Cache: Postgres `django_cache` (`DatabaseCache`); sessions: `django_session`
  (`backends.db`). No Redis.
- Legacy SQLite file: `/srv/containers/sbdgsite/db/db.sqlite3` (rollback/archive).
- Networks: `umami` + `pg-db`; media volume `/srv/containers/sbdgsite/media`.
- `/cms/` is Wagtail admin; `/admin/` Django admin; `/healthz/` DB probe.

## Deploying Jaroel (`www.jaroel.nl`)

Repo: `jaroel/jaroel-site` (Solid 2 + Bun). `./deploy.sh` builds, loads image,
restarts `jaroelsite.service`. No database/migrations. Server-side pageviews are
sent from `server.bun.ts` on HTML `GET` 200 to `http://umami:3000/api/send`
(website ID in code). No Umami client scripts should appear in page HTML.

Rollback relies on digest/previous image; build output is arch-independent except
the included Bun binary.

## Deploying DinxperFM (`www.dinxperfm.nl`)

Repo: `dfm/solid-bun` on branch `bun` (Solid 2 + Bun). `./deploy.sh` builds,
loads image, restarts `dfmsite.service`. Server-side pageviews live in
`server.bun.ts`: prerendered `/` route and SSR HTML 200 pages (e.g. `/uzg/`),
skipping assets/audio/robots/errors. No Umami client scripts.

## Containers and networks

```sh
sudo systemctl status pg-db umami sbdgsite jaroelsite dfmsite nginx
sudo journalctl -u umami -f
sudo podman logs --tail 80 umami
sudo podman exec -it systemd-sbdgsite sh
sudo podman exec systemd-sbdgsite uv run manage.py shell
```

Actual container names: `systemd-nginx`, `systemd-dfmsite`,
`systemd-jaroelsite`, `systemd-sbdgsite`, `umami`, `pg-db`.

Network membership:

| Container | Networks |
|---|---|
| `pg-db` | `pg-db` |
| `umami` | `pg-db`, `umami` |
| `systemd-jaroelsite`, `systemd-dfmsite` | `umami` |
| `systemd-sbdgsite` | `umami`, `pg-db` |

Verify after changes:

```sh
for c in pg-db umami systemd-jaroelsite systemd-dfmsite systemd-sbdgsite; do
  printf '%s: ' "$c"
  sudo podman inspect "$c" --format '{{range $k, $v := .NetworkSettings.Networks}}{{$k}} {{end}}'
done

# Umami reaches Postgres:
sudo podman exec umami node -e 'const net=require("net");const s=net.connect(5432,"pg-db",()=>{console.log("ok");s.end()});s.on("error",e=>{console.error(e.message);process.exit(1)})'

# Apps reach Umami but NOT Postgres:
sudo podman exec systemd-jaroelsite bun -e 'const r=await fetch("http://umami:3000/api/heartbeat");console.log(r.status);try{await fetch("http://pg-db:5432",{signal:AbortSignal.timeout(1500)});process.exit(1)}catch{console.log("pg-db blocked")}'
```

Systemd unit edits: edit `/etc/containers/systemd/*.container|network`, then
`sudo systemctl daemon-reload` and restart affected units. Back up live units
first; live SBDG has drifted from cloud-init historically.

## PostgreSQL (`pg-db`)

```sh
sudo podman ps --filter name=pg-db
sudo podman exec pg-db pg_isready -U postgres -d postgres
sudo podman exec pg-db psql -U postgres -d postgres
sudo podman exec pg-db psql -U sbdg -d sbdg
sudo podman exec pg-db psql -U umami -d umami
```

- Image `postgres:18-alpine`; data `/srv/containers/pg-db/data` mounted at
  `/var/lib/postgresql`; `TZ=UTC`; no host-published port.
- Roles/databases: `postgres` admin superuser (password `/etc/pg-db.env`);
  regular `umami` owns `umami` DB (password only in `/etc/umami.env`);
  regular `sbdg` owns `sbdg` DB (password only in `/etc/sbdgsite.env`);
  `umami_bootstrap` is the original bootstrap superuser renamed, null password,
  unused (PostgreSQL forbids demoting it).
- Local socket connections inside the container trust the OS user, so
  `podman exec pg-db psql -U postgres` needs no password.
- Fresh init defaults to superuser `postgres`. Run
  `/usr/local/bin/pg-bootstrap-umami` and `/usr/local/bin/pg-bootstrap-sbdg` after
  first start to create regular app roles/databases; both read passwords from
  their app env file and are idempotent.
- New app DB example:

  ```sql
  CREATE ROLE foo LOGIN NOSUPERUSER NOCREATEDB NOCREATEROLE PASSWORD '<hex>';
  CREATE DATABASE foo OWNER foo;
  ```

  Postgres cannot demote the bootstrap superuser; if migrating an existing
  cluster, rename it (e.g. `umami_bootstrap`) and recreate the app role, then
  transfer table ownership.

SBDG DB config: 2 Gunicorn workers × 2 threads (`gthread`), `CONN_MAX_AGE=60`,
`CONN_HEALTH_CHECKS=True`, no pool/pooler. Pooling only if moving to ASGI or
higher concurrency; requires `psycopg[pool]`, `CONN_MAX_AGE=0`, pool `max_lifetime`.

## Umami

- URL: `https://umami.jaroel.nl` (dashboard/login/links/pixels/shares/API/MCP).
  App is public; protect admin with strong password + 2FA.
- Container `umami` on `umami` + `pg-db`; env `/etc/umami.env` (keys:
  `DATABASE_URL`, `APP_SECRET`, `TWO_FACTOR_ENCRYPTION_KEY`). Unit adds
  `CLIENT_IP_HEADER=X-Real-IP`, telemetry/update disabled, MCP/test console on.
  `PRIVATE_MODE` deliberately unset for favicons/link previews.
- `umami.jaroel.nl/api/heartbeat` is the health check. Startup runs Prisma
  migrations automatically.
- Upgrades: dump DB first (`umami-backup.service`), bump pinned image tag in
  cloud-init + host unit, `podman pull`, restart **pg-db/umami** as needed.
  No auto-update; rollback after migrations may require restoring the dump.
- Pageviews are server-side from all three sites; browser scripts are gone.
  Existing Umami websites/data are kept.
- Replays/heatmaps/performance/errors are currently disabled. Enabling client
  tracking would require ePrivacy consent review/masking/privacy policy changes.
- If rotating the first-party prefix: update `umami-locations.conf` (cloud-init +
  live) and the URL used by each site's server code; no Umami restart needed.

## Secrets

Host-only env files, root:root mode `0600`:

| File | Keys |
|---|---|
| `/etc/pg-db.env` | `POSTGRES_PASSWORD` (admin `postgres`) |
| `/etc/umami.env` | `DATABASE_URL`, `APP_SECRET`, `TWO_FACTOR_ENCRYPTION_KEY` |
| `/etc/sbdgsite.env` | `SECRET_KEY`, `DATABASE_URL` |

Never commit values or print them. Inspect keys only:

```sh
sudo cut -d= -f1 /etc/umami.env /etc/sbdgsite.env /etc/pg-db.env
sudo stat -c '%a %U:%G %n' /etc/umami.env /etc/sbdgsite.env /etc/pg-db.env
```

Rotating an app DB password needs both the Postgres role password and its
`DATABASE_URL` updated; changing `POSTGRES_PASSWORD` in `/etc/pg-db.env` after
init does not change existing roles. Back up these files offline separately;
they are not in DB/media backups.

## Backups

Local timers, daily, `14`-day retention:

| Timer | Script | Output dir | Contents |
|---|---|---|---|
| `umami-backup.timer` | `/usr/local/bin/umami-backup` | `/var/backups/umami` | `umami-YYYY-MM-DD.sql.gz` |
| `sbdg-backup.timer` | `/usr/local/bin/sbdg-backup` | `/var/backups/sbdg` | `sbdg-db-YYYY-MM-DD.sql.gz`, `sbdg-media-YYYY-MM-DD.tar.gz` |

```sh
systemctl list-timers 'umami-backup.timer' 'sbdg-backup.timer'
sudo systemctl start sbdg-backup.service
systemctl show sbdg-backup.service -p Result -p ExecMainStatus
sudo ls -lh /var/backups/sbdg /var/backups/umami
sudo sh -c 'gzip -t /var/backups/sbdg/sbdg-db-*.sql.gz'
```

**SBDG restore test** (scratch DB; tested):

```sh
sudo podman exec pg-db psql -U postgres -d postgres -c 'CREATE DATABASE sbdg_restore_test OWNER sbdg;'
gzip -dc /var/backups/sbdg/sbdg-db-YYYY-MM-DD.sql.gz | \
  sudo podman exec -i pg-db psql -U sbdg -d sbdg_restore_test -v ON_ERROR_STOP=1
sudo podman exec pg-db psql -U sbdg -d sbdg_restore_test -Atc 'select count(*) from wagtailcore_page;'
sudo podman exec pg-db psql -U postgres -d postgres -c 'DROP DATABASE sbdg_restore_test;'
```

Media restore: `sudo tar -xzf /var/backups/sbdg/sbdg-media-YYYY-MM-DD.tar.gz -C /srv/containers/sbdgsite`.

**Umami restore**: dump with same `pg_dump`/`gzip`; restore into scratch DB owned
by `umami`; watch for extension-dependent objects (pgcrypto) and create extensions
as `postgres` if needed. Test a full restore before relying on it.

No offsite copy yet — biggest gap. Copy `/var/backups/{sbdg,umami}` and the env
files to encrypted offsite storage with a tested restore.

## Troubleshooting

- **Site 502 / SBDG `/healthz/` fails**: `systemctl status sbdgsite`; check
  `/etc/sbdgsite.env` exists and mode 600; `sudo podman exec systemd-sbdgsite uv run
  manage.py check` (needs env from container); check `pg-db` up and
  `sbdg` role can connect; check container is on `pg-db` + `umami` networks.
- **SBDG pageview not appearing**: confirm `sbdgsite` on `umami` network and
  `http://umami:3000/api/heartbeat` 200 from container; check Umami DB/health;
  pageviews only tracked for HTML 200 `GET` public Wagtail pages with UA header.
- **Umami 502**: `docker logs`/`podman logs umami`; check `pg-db` ready and role
  `umami` can connect; check `/api/heartbeat`.
- **Pageview not appearing on Jaroel/DinxperFM**: they need `umami` network;
  verify container membership; internal URL is `http://umami:3000/api/send`.
  Direct browser requests to `/p/25a9dba42e0f/...` are not used by the sites.
- **Old `/umami/...` path 404**: expected; those routes were removed.
- **First-party path rotated?** Update nginx include and site code; test exact
  `t.js`, `api/send`, recorder config; broad prefix must stay 404.
- **Certbot failed**: HTTP-only block must exist and port 80 reachable; check
  `/var/www/letsencrypt/.well-known/acme-challenge/` and permissions.
- **Safari streaming audio (`stream.dinxperfm.nl`)**: Safari opens a
  `Range: bytes=0-1` probe plus a normal request; reply to that probe with
  `audio/mpeg` and `Content-Range: bytes 0-1/*` to avoid a duplicate stream.

```nginx
server {
  listen 443 ssl;
  server_name stream.example.com;
  default_type audio/mpeg;
  location / {
    if ($http_range ~ ^bytes=0-1$) {
      add_header Accept-Ranges "bytes";
      add_header Content-Range "bytes 0-1/*";
      return 206 "ID";
    }
    proxy_pass http://backend.internal;
  }
}
```
