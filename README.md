# Hosting

Cloud-init + podman/quadlet setup for the VMs that run this machine's sites,
including www.sbdg.eu.

- `cloud-init.yaml` — main VM (`web1.jaroel.nl`): nginx reverse proxy, podman,
  quadlet units for `sbdgsite`, `dfmsite`, `jaroelsite` and `sbdgredis`
- `cloud-init-orb.yaml` — OrbStack dev VM variant
- `push_containers.sh` — scratch `docker save | podman load` commands for the
  other sites

Operational procedures live in [RUNBOOK.md](RUNBOOK.md): certificates, deploys,
container and nginx operations, secrets, backups, troubleshooting.

References:

- <https://jameskiefer.com/posts/manage-a-docker-container-on-an-ubuntu-vm-using-just-cloud-init/>
- <https://github.com/containers/podman/blob/main/docs/tutorials/rootless_tutorial.md>
- <https://docs.podman.io/en/v4.6.0/markdown/podman-systemd.unit.5.html>
