# Runbook

Operational steps for `web1.jaroel.nl`. Config for the box lives in
`cloud-init.yaml`; cloud-init only applies it at first boot, so later changes are
copied to the host by hand (see [Nginx](#nginx)).

## Boxes

| host | what |
|---|---|
| `web1.jaroel.nl` | nginx, podman, all site containers |
| OrbStack VM | dev copy, created with `cloud-init-orb.yaml` |

Rebuild a dev VM:

```sh
orbctl delete fedora && orbctl create -a arm64 fedora fedora -u roel -c ./cloud-init-orb.yaml && ssh root@fedora@orb
cloud-init status
tail /var/log/cloud-init.log
tail /var/log/cloud-init-output.log
```

## Certificates

```sh
alias certbot='podman run -it --rm --name certbot -v "/etc/letsencrypt:/etc/letsencrypt:z" -v "/var/lib/letsencrypt:/var/lib/letsencrypt:z" -v "/var/www/letsencrypt:/var/www/letsencrypt:z" certbot/certbot'
certbot certonly --webroot -w /var/www/letsencrypt -d www.dinxperfm.nl -d dinxperfm.nl
certbot certonly --webroot -w /var/www/letsencrypt -d www.jaroel.nl -d jaroel.nl -d www.roelbruggink.nl -d roelbruggink.nl
certbot certonly --webroot -w /var/www/letsencrypt -d www.sbdg.eu -d sbdg.eu
chmod -R 755 /etc/letsencrypt/{live,archive}
```

Renewal: `certbot-renew.timer` (see `cloud-init.yaml`), then reload nginx.

## Deploying sbdgsite

Built on the dev machine, shipped as an image, restarted by systemd:

```sh
./deploy.sh            # in the wagtail repo: checks, build, push, migrate, restart, smoke
```

Migrations are not part of the container start command. `deploy.sh` runs
`manage.py migrate --noinput` in a throwaway container of the freshly loaded
image before the old container is replaced, so a failed migration leaves the
running site untouched. For a restart outside `deploy.sh`, run them by hand
first (same volumes, same image):

```sh
sudo podman run --rm --network sbdg.network \
    -e SECRET_KEY="$(sudo podman exec sbdgsite printenv SECRET_KEY)" \
    -v /srv/containers/sbdgsite/db:/app/src/db:z \
    -v /srv/containers/sbdgsite/media:/app/src/media:z \
    "$(sudo podman images --format '{{.Repository}}:{{.Tag}}' | grep -m1 sbdgsite:latest)" \
    uv run manage.py migrate --noinput
```

`AutoUpdate=local` is deliberately not set on the unit: it would restart onto a
new image without migrating. `deploy.sh` is the single deploy path.
`docker save | podman load` is slow and causes a short restart window; there is
no staged rollout.

Rollback: `podman load` replaces the `sbdgsite:latest` tag, so the previous
image is only reachable by digest. Find it and start it manually:

```sh
sudo podman images --digests | grep sbdgsite
sudo podman run -d --name sbdgsite-old \
  --network sbdg.network -p 127.0.0.1:3004:8000 \
  -v /srv/containers/sbdgsite/media:/app/src/media:z \
  -v /srv/containers/sbdgsite/db:/app/src/db:z \
  docker.io/sbdgsite@sha256:<digest>
```

Tagging images with the git sha instead of only `latest` is still a TODO.

## Container operations

```sh
sudo systemctl status sbdgsite
sudo journalctl -u sbdgsite -f          # app + gunicorn logs
sudo podman ps --format '{{.Names}} {{.Status}} {{.Ports}}'
sudo podman exec -it sbdgsite sh        # shell inside the app container
sudo podman exec -it sbdgsite uv run manage.py shell
```

Endpoints: app on `127.0.0.1:3003` (container port 8000), `/healthz/` returns
`ok` when the worker and database are healthy, nginx is the only ingress.

## Secrets

`cloud-init.yaml` intentionally has `Environment=SECRET_KEY=` with an empty
value. Override it on the host with a systemd drop-in — never commit the value:

```sh
sudo mkdir -p /etc/systemd/system/sbdgsite.service.d
sudo sh -c 'printf "[Service]\nEnvironmentFile=/etc/sbdgsite.env\n" \
  > /etc/systemd/system/sbdgsite.service.d/secret.conf'
sudo sh -c 'umask 077; printf "SECRET_KEY=%s\n" "$(openssl rand -hex 50)" > /etc/sbdgsite.env'
sudo systemctl daemon-reload && sudo systemctl restart sbdgsite
```

Confirm what is actually running:

```sh
sudo systemctl show sbdgsite -p Environment
sudo podman exec sbdgsite printenv SECRET_KEY | wc -c   # expect > 50
```

## Nginx

Config lives on the host at `/etc/nginx-conf/nginx.conf` (`cloud-init.yaml`
writes it there). The unit bind-mounts the **directory**
`/etc/nginx-conf` and starts nginx with `-c /etc/nginx-conf/nginx.conf`. The
image's own `/etc/nginx` is untouched, so `mime.types`, `modules` and `conf.d`
still come from the image.

To change it:

```sh
# edit cloud-init.yaml, then copy the rendered nginx.conf to the host
scp rendered-nginx.conf admin@web1.jaroel.nl:/tmp/nginx.conf
ssh admin@web1.jaroel.nl sudo cp /tmp/nginx.conf /etc/nginx-conf/nginx.conf
ssh admin@web1.jaroel.nl sudo systemctl reload nginx
```

`systemctl reload` first runs `nginx -t -c /etc/nginx-conf/nginx.conf`; a bad
config aborts the reload and the old workers keep serving. Overwriting in place
with `cp` keeps the mount's SELinux label. If the file is instead replaced
(`mv`, `install`, an editor that renames a temp file), finish with `sudo
systemctl restart nginx`: a fresh container re-applies the `:z` label at start.
Restart is required anyway when `listen` lines change (e.g. adding QUIC
sockets).

Always pass `-c` when testing by hand. The bare path is the image's default
config and can test green while the live config is broken:

```sh
sudo podman exec systemd-nginx nginx -t -c /etc/nginx-conf/nginx.conf
sudo podman exec systemd-nginx nginx -T -c /etc/nginx-conf/nginx.conf | head -20
```

Verify the container reads the current file:

```sh
sha256sum /etc/nginx-conf/nginx.conf
sudo podman exec systemd-nginx sha256sum /etc/nginx-conf/nginx.conf
```

### Post-quantum key exchange

`ssl_ecdh_curve` starts with `X25519MLKEM768`, the hybrid Chrome/Edge 131+,
Firefox 132+ and Safari 26+ send by default. It needs OpenSSL 3.5+; the nginx
image ships it (`nginx -V` shows the running OpenSSL version). Certificates stay
classical: Let's Encrypt targets ML-DSA / Merkle Tree Certificates in 2027.

Verify the hybrid and the classical fallback:

```sh
openssl s_client -connect www.jaroel.nl:443 -servername www.jaroel.nl \
  -groups X25519MLKEM768 </dev/null 2>&1 | grep -E 'Negotiated TLS1.3 group|New,'
# expect: Negotiated TLS1.3 group: X25519MLKEM768

openssl s_client -connect www.jaroel.nl:443 -servername www.jaroel.nl \
  -groups X25519 </dev/null 2>&1 | grep 'Peer Temp Key'
# expect: Peer Temp Key: X25519
```

### Moving an existing host to the mounted directory

One-time, on hosts provisioned before the directory mount:

```sh
sudo mkdir -p /etc/nginx-conf
sudo cp /etc/nginx/nginx.conf /etc/nginx-conf/nginx.conf
sudo chmod 0644 /etc/nginx-conf/nginx.conf

# validate the new path/mount before the running service depends on it
sudo podman run --rm \
  -v /etc/nginx-conf:/etc/nginx-conf:z,ro \
  -v /etc/letsencrypt:/etc/letsencrypt:ro \
  -v /var/www/letsencrypt:/var/www/letsencrypt:ro \
  docker.io/nginx nginx -t -c /etc/nginx-conf/nginx.conf

# edit /etc/containers/systemd/nginx.container (Volume, Exec, ExecReload), then
sudo systemctl daemon-reload
sudo systemctl restart nginx
sudo podman exec systemd-nginx nginx -T -c /etc/nginx-conf/nginx.conf | head -20
sudo rm /etc/nginx/nginx.conf   # stale copy, do not edit
```

`/static/` is proxied to the app (WhiteNoise, includes its own cache headers).
`/media/images/` is served straight from the mounted media dir with a one-year
immutable cache; every other `/media/` path is denied on purpose — documents go
through Wagtail's serve view, original images are unlinked.

## Backups

**Not automated yet.** That is the biggest operational gap: one host, one SQLite
file, one media directory, no copy anywhere else. Suggested starting point:

```sh
sudo sqlite3 /srv/containers/sbdgsite/db/db.sqlite3 \
  ".backup '/var/backups/sbdgsite/db-$(date +%F).sqlite3'"    # WAL-safe
sudo restic backup /var/backups/sbdgsite /srv/containers/sbdgsite/media
```

Run it from a systemd timer, ship to offsite storage, keep a rotating window,
and rehearse a restore before trusting it.

## Troubleshooting notes

Safari streaming audio (other site): Safari opens two streams per audio element,
one `Range: bytes=0-1` probe plus a normal request. Answering the probe with a
correct `audio/mpeg` content type and `Content-Range: bytes 0-1/*` avoids the
duplicate stream. Full config and curl trace are in the old README, reproduced
below.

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
