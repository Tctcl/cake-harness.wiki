# Configuration

Two kinds of setting:

- **`/var/lib/tctcl-platform/.env`** — read by compose, and by the app container
  through `env_file`-style interpolation in `deploy/compose.yaml`. Written once
  by the installer, mode 0600, never regenerated. The installer rewrites the five
  channel/image lines on every run and leaves everything else alone.
- **Process environment inside the app container** — `apps/backend/src/config.ts`
  is the only module that reads it. It validates the whole environment with zod
  at startup and either narrows it or refuses to boot with
  `Invalid environment configuration:` and one line per problem. A checkout's
  `.env` (via `process.loadEnvFile()`) fills variables the process environment
  does not already set; a missing file is normal.

## `.env` keys (`deploy/.env.example` is the shape)

| Key | Default / generated | Read by | Meaning |
| --- | --- | --- | --- |
| `INSTALL_DIR` | `/opt/tctcl-platform` | compose | Where the code lives; replaced on upgrade. |
| `STATE_DIR` | `/var/lib/tctcl-platform` | compose | Where state lives; never touched by an upgrade. |
| `DOMAIN` | — (required on first install) | compose (`Host()` rule) | The hostname Traefik serves and Let's Encrypt issues for. |
| `ACME_EMAIL` | `admin@$DOMAIN` | compose | Let's Encrypt contact. |
| `POSTGRES_DB` | `tctcl` | compose | Database name. |
| `POSTGRES_USER` | `tctcl` | compose | Database user. |
| `POSTGRES_PASSWORD` | generated (`openssl rand -hex 32`) | compose | Database password. Never regenerated. |
| `TCTCL_CHANNEL` | `production` | compose → `TCTCL_CHANNEL` | `production` or `staging`. Rewritten on every run. |
| `TCTCL_VERSION` | the release, empty on staging | compose → `TCTCL_VERSION` | `X.Y.Z`; empty means "no version to compare". Rewritten on every run. |
| `TCTCL_IMAGE` | `ghcr.io/tctcl/tlabs-platform:<tag>` | compose | The product image. Rewritten on every run. |
| `TCTCL_WORKSPACE_IMAGE` | `ghcr.io/tctcl/tlabs-platform/workspace:<tag>` | compose | The environment image. Rewritten on every run. |
| `TCTCL_CIPHERGATE_IMAGE` | `ghcr.io/tctcl/tlabs-platform/ciphergate:<tag>` | compose | The secrets store image. Rewritten on every run. |
| `UPDATE_CHECK_INTERVAL_MS` | `900000` | compose → backend | How often to ask GitHub for the newest release; `0` turns it off. |
| `CIPHERGATE_TOKEN` | generated once (consumer `tctcl-backend`) | compose → backend | The reader key that opens the store. The one secret `.env` must keep, because it is what opens the store. |
| `SECRET_KEY` | generated once (`openssl rand -hex 32`) | compose → backend | Seals TOTP secrets and stored provider keys. **Never regenerate.** |

`TRUST_PROXY` is not in `.env`: `deploy/compose.yaml` sets it to `"true"` because
Traefik terminates TLS. `CIPHERGATE_URL` (`http://ciphergate:8400`),
`WORKSPACE_BACKEND_URL` (`http://app:8080`), `WORKSPACE_NETWORK`
(`tctcl-workspaces`) and `DOCKER_HOST` (`tcp://socket-proxy-rw:2375`) are set by
compose too, not by `.env`. `NODE_ENV`, `HOST`, `PORT` and `FRONTEND_DIR` come
from the image.

## Every variable `apps/backend/src/config.ts` reads

| Variable | Default | Notes |
| --- | --- | --- |
| `NODE_ENV` | `development` | `development` \| `test` \| `production`. Image sets `production`. |
| `HOST` | `127.0.0.1` | Image sets `0.0.0.0`. |
| `PORT` | `8080` | 1–65535. |
| `LOG_LEVEL` | `info` | `fatal` \| `error` \| `warn` \| `info` \| `debug` \| `trace` \| `silent`. |
| `DATABASE_URL` | — (required) | `postgres://` or `postgresql://`. The backend has no storage without it. |
| `DATABASE_POOL_SIZE` | `10` | 1–100. |
| `DOCKER_HOST` | `unix:///var/run/docker.sock` | `unix:///path` or `tcp://host:port`; anything else is a startup failure. Compose sets the read-write proxy. |
| `WORKSPACE_IMAGE` | `tctcl/dev-env:dev` | The image a new environment is created from unless it records another. Compose sets the released tag. |
| `WORKSPACE_BACKEND_URL` | unset | `http://` or `https://`. **Both or neither** with `WORKSPACE_NETWORK` — setting one alone is a startup failure. Trailing slashes are stripped. |
| `WORKSPACE_NETWORK` | unset | The Docker network a workspace container joins. Both or neither. |
| `TCTCL_CHANNEL` | `production` | `production` \| `staging`. Decides whether a version comparison means anything. |
| `TCTCL_VERSION` | unset | Must be `X.Y.Z`. Empty string is treated as unset (compose passes `''` through). |
| `UPDATE_CHECK_INTERVAL_MS` | `900000` | Integer ≥ 0; `0` disables the check. |
| `FRONTEND_DIR` | unset | The built SPA to serve; unset when Vite serves the frontend. Image sets `/app/public`. |
| `TERMINAL_MAX_SESSIONS` | `8` | 1–32 sessions per environment. |
| `TERMINAL_SCROLLBACK_BYTES` | `262144` | 0–4194304 bytes replayed on reattach, per session. |
| `TERMINAL_IDLE_TIMEOUT_MS` | `1800000` | Reap a session with no client attached; `0` never reaps. |
| `CIPHERGATE_URL` | unset | `http://` or `https://`. **Both or neither** with `CIPHERGATE_TOKEN`. |
| `CIPHERGATE_TOKEN` | unset | The reader key. A half-configured store is a startup failure. |
| `SECRET_KEY` | unset | Minimum 16 characters, hashed to a 32-byte key. **Required when `NODE_ENV=production`.** Unset in development derives a stable throwaway key from `DATABASE_URL` and emits `TCTCL_DERIVED_SECRET` once. |
| `TRUST_PROXY` | `false` | Literal `"true"` or `"false"` only — not coerced, so `"false"` is not `true`. Makes `X-Forwarded-*` believed and the cookie `Secure`. |

## Changing a value

Edit `/var/lib/tctcl-platform/.env`, then re-run the stack:

```bash
docker compose --env-file /var/lib/tctcl-platform/.env \
  -f /opt/tctcl-platform/compose.yaml up -d
```

Two rules that are not negotiable:

- **Never regenerate `SECRET_KEY`.** Everything sealed with it becomes
  unreadable: every TOTP enrolment and every stored provider key.
- **Never edit `POSTGRES_PASSWORD`** unless the database's password changes with
  it. The installer will not do either for you.
