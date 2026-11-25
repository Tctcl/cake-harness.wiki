# Install

One script, one host, two channels. `deploy/install.sh` is both the installer and
the updater; there is no other install path.

## Channels

| channel | what it follows | what you need |
| --- | --- | --- |
| `production` (default) | a released version, `X.Y.Z`. `--version latest` resolves the newest release through GitHub and pins a concrete version, so nothing drifts afterwards. | the release bundle, downloaded by the script |
| `staging` | the moving `staging` tag, rebuilt on every push to `main` | a git checkout of `main` — nothing tags a staging commit, so there is no bundle to download |

`dev` is not an install: it is this repository and `pnpm dev`, with no container
on the machine. `install.sh --channel dev` refuses.

## Production

```bash
curl -fsSL https://github.com/Tctcl/tlabs-platform/releases/download/v0.1.0/install.sh -o install.sh
less install.sh
sudo bash install.sh --domain chat.example.com --acme-email you@example.com
```

Fetch the `install.sh` of the version you want, read it, then run it as root.

## Staging

```bash
git clone https://github.com/Tctcl/tlabs-platform.git && cd tlabs-platform
sudo bash deploy/install.sh --channel staging --domain chat.example.com --acme-email you@example.com
```

From a checkout the script assembles the same flat layout the release bundle has:
`deploy/`'s files plus `infrastructure/`'s updater script and systemd units, all
into `/opt/tctcl-platform`.

## Flags

| Flag | Meaning |
| --- | --- |
| `--version X.Y.Z` | release to install. Default `latest`. Must be `X.Y.Z` or `latest`; refused with `--channel staging`. |
| `--channel production\|staging` | which channel this install follows. Default: the channel already recorded in `/var/lib/tctcl-platform/.env`, otherwise `production`. |
| `--domain HOST` | hostname to serve. Required on a first install; must be a bare hostname like `chat.example.com`. |
| `--acme-email ADDR` | Let's Encrypt contact. Default `admin@HOST`. |
| `--admin-user NAME` | username of the first admin, created once. Default `admin`. |
| `--dry-run` | print every change instead of making it. Needs no root. |
| `-h`, `--help` | usage. |

A re-run without `--channel` keeps what `.env` records, so a staging install is
never quietly moved onto releases. Switching channels is a re-run with a
different `--channel`.

## What it does, in order

Every step is idempotent, and an existing `.env` is never rewritten — the secrets
in it are the deployment.

1. **Validate.** Channel, version format, `--domain` shape, `linux/amd64`, root
   (skipped for `--dry-run`).
2. **Check the OS.** Warn, not fail, when it is not Ubuntu.
3. **Resolve the version.** `latest` is read from the GitHub releases redirect.
   On staging the tag is `staging`.
4. **Resolve the images.** Three GHCR images at that tag: the product image, the
   workspace image, the CipherGate image.
5. **Install Docker** from `download.docker.com` if `docker compose version`
   does not already work.
6. **Fetch the bundle** into `/opt/tctcl-platform` (`INSTALL_DIR`) — copy it from
   the checkout, use the bundle beside the script, or download and unpack the
   release tarball.
7. **Prepare the host.** Create `/var/lib/tctcl-platform` with `traefik/`,
   `workspaces/`, `backups/`, mode 0750; create the `tctcl-updater` group (gid
   `1001`) and `/run/tctcl`.
8. **Write `.env`** (mode 0600) on a first install: `DOMAIN`, `ACME_EMAIL`, a
   generated Postgres password, a generated `SECRET_KEY`, and the channel and
   image lines. On every run the five channel/image lines are rewritten.
9. **Provision the secrets store.** Generate `ciphergate/gateway.key` if absent,
   run `gateway init` if `gateway.db` is absent (the admin key it prints is
   recorded once), and create the backend's reader consumer `tctcl-backend`,
   writing its key into `.env` as `CIPHERGATE_TOKEN`.
10. **Start the stack** — `compose pull`, `compose up -d --remove-orphans`.
11. **Create the first admin.** Wait up to two minutes for `/health`, then run
    `node dist/bootstrap-admin.js <user>` inside the app container with a
    generated password on stdin. `created` records the password; `exists`
    changes nothing. This is what turns single-user mode off.
12. **Install the update socket** — the two systemd units and
    `systemctl enable --now tctcl-updater.socket`.
13. **Print a summary** with the channel, version, directories, the credentials
    file and the URL.

## First-run credentials

```
/var/lib/tctcl-platform/first-run-credentials
```

Root only, mode 0600, appended to and never rewritten. It holds:

- `Admin username` and `Admin password` — the first sign-in.
- `CipherGate admin API key` — printed once by `gateway init` and stored nowhere
  else.

```bash
sudo cat /var/lib/tctcl-platform/first-run-credentials
```

Move both values into a password manager and delete the file. A re-run never
resets the admin password (the account already has one), and never resets the
secret key, the Postgres password or the consumer key.

## Next, by hand

- Point the domain's A/AAAA record at this server.
- Allow 80/tcp and 443/tcp (and 22/tcp if you use a firewall).
- Copy `ciphergate/gateway.key` somewhere safe, **away from** the database.
