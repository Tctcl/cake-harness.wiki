# Upgrading

Upgrading is re-running the installer. Same code path as the install: fetch the
new bundle, rewrite `TCTCL_VERSION` and the image lines in `.env`, `compose
pull`, `compose up -d`.

## Production

```bash
sudo /opt/tctcl-platform/install.sh --version 0.2.0
```

Every first-party image is referenced by exact version, so the stack always names
what it runs and there is no `latest` to drift. Use `--version latest` to resolve
and pin the newest release deliberately.

## Staging

```bash
cd tlabs-platform && git pull
sudo bash deploy/install.sh --channel staging
```

The channel is kept from `.env` even without `--channel`, so a staging install
stays on the moving `staging` tag. `TCTCL_VERSION` is empty on staging, because a
moving tag has no version to compare against.

## What is preserved

- `/var/lib/tctcl-platform/.env` — never rewritten apart from the five
  channel/image lines. The Postgres password, `SECRET_KEY` and
  `CIPHERGATE_TOKEN` in it survive.
- `traefik/acme.json`, `ciphergate/gateway.db` and `gateway.key`,
  `workspaces/`, `backups/`, `first-run-credentials`.
- The Postgres named volume `tctcl_postgres-data`.
- The admin account: `bootstrap-admin.js` answers `exists` for an owner that
  already has a password, so an upgrade never resets it.

`/opt/tctcl-platform` is replaced on every upgrade.

## Rollback

```bash
sudo /opt/tctcl-platform/install.sh --version 0.1.0
```

That works **unless a migration ran**. The backend owns its schema
(`apps/backend/src/storage/postgres/`), `MIGRATIONS[n]` only moves forward, and an
older backend against a newer schema is not supported. Rolling back past a
migration means restoring the pre-upgrade database dump:

```bash
# with the stack stopped, into the postgres service
docker compose --env-file /var/lib/tctcl-platform/.env \
  -f /opt/tctcl-platform/compose.yaml exec -T postgres \
  psql -U tctcl -d tctcl < pre-upgrade.sql
```

Take the dump before upgrading. There is no automated backup (`docs/deferred.md`,
item 15), so `pg_dump` is the copy of record and the only way back.

## The update notice

The backend asks GitHub for `releases/latest` every 15 minutes
(`UPDATE_CHECK_INTERVAL_MS`; `0` turns it off) and reports whether this install is
behind. The sidebar links to it, and `GET /updates` returns the last answer
without touching the network. It is a notification, not an updater: nothing is
downloaded and nothing is restarted.

The update socket (`/run/tctcl/updater.sock`) accepts `UPDATE X.Y.Z` and runs the
installer with its output tee'd to `updater.log`, but **no backend code writes to
it yet**.

Applying an update is always `install.sh` on the host.
