# Requirements

One machine, and nothing else on it. That is the only supported target
(`docs/deployment.md`, "One host, nothing else").

## Host

| Item | Requirement |
| --- | --- |
| OS | A freshly installed Ubuntu server |
| Architecture | `linux/amd64` — the images are published for amd64 only, and `install.sh` refuses any other `uname -m` |
| Docker | Installed by `install.sh` from Docker's apt repository if `docker compose version` does not already work |
| Disk | Not specified. The stack writes to `/opt/tctcl-platform`, `/var/lib/tctcl-platform` and the named volume `tctcl_postgres-data` |

`install.sh` reads `/etc/os-release` and warns — it does not refuse — when the
distribution is not Ubuntu. Anything else may need a different Docker repository.

## DNS

An A (or AAAA) record pointing the domain at this server. Traefik requests the
certificate for the hostname it is given, so the record must resolve before
issuance.

## Ports

| Port | Why |
| --- | --- |
| 22/tcp | SSH. The installer never touches `sshd` or the firewall. |
| 80/tcp | Traefik's `web` entrypoint. It redirects everything to https. |
| 443/tcp | Traefik's `websecure` entrypoint, and TLS-ALPN certificate issuance. |

Certificate issuance uses the **TLS-ALPN challenge**, which needs only 443 — a
wrong port 80 forward cannot silently block a certificate.

## Manual, on purpose

Two things the installer will not do, and will not do later either:

- **Harden sshd** — `PasswordAuthentication no`, `PermitRootLogin no`. A script
  that rewrites `sshd_config` on a box somebody is currently SSH'd into is how
  people lock themselves out.
- **Open the firewall** — 22, 80 and 443.

## About running as a normal user

The stack is started with `sudo`, and the compose stack runs Docker containers.
Membership of the `docker` group is root-equivalent on the host. A normal user
buys file ownership and the discipline of `sudo`, not containment.
