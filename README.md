# Hosting

Cloud-init + Podman/Quadlet setup for `web1.jaroel.nl` (Fedora 45): nginx
reverse proxy, site containers, Umami analytics, and shared PostgreSQL.

## Docs

- [ARCHITECTURE.md](ARCHITECTURE.md) — services, networks, data, analytics, backups, design notes
- [RUNBOOK.md](RUNBOOK.md) — deploys, certificates, nginx, Postgres, Umami, backups, troubleshooting

## Files

- `cloud-init.yaml` — first-boot config for `web1.jaroel.nl`: packages, nginx,
  Podman units, backup/bootstrap scripts, directories. Live hosts get later
  changes copied manually per RUNBOOK.
- `push_containers.sh` — scratch `docker save | podman load` commands.

## Services

| Service | Unit / container | Public entry | Internal |
|---|---|---|---|
| nginx | `nginx.service` / `systemd-nginx` | 80/443 | host network |
| DinxperFM | `dfmsite.service` / `systemd-dfmsite` | `www.dinxperfm.nl` | `127.0.0.1:3001` |
| jaroel.nl | `jaroelsite.service` / `systemd-jaroelsite` | `www.jaroel.nl` | `127.0.0.1:3002` |
| SBDG | `sbdgsite.service` / `systemd-sbdgsite` | `www.sbdg.eu` | `127.0.0.1:3003` |
| Umami | `umami.service` / `umami` | `umami.jaroel.nl` | `127.0.0.1:3004` |
| PostgreSQL 18 | `pg-db.service` / `pg-db` | internal only | `pg-db:5432` |

Databases: `umami` and `sbdg` on shared `pg-db`. Daily local backups live in
`/var/backups/umami` and `/var/backups/sbdg` (no offsite copy yet).

Sites send analytics server-side to Umami; no Umami client scripts are loaded in
browsers.
