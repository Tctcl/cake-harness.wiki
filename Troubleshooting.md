# Troubleshooting

Every check below is read-only. The stack is one compose file, so the same two
flags answer almost every question:

```bash
docker compose --env-file /var/lib/tctcl-platform/.env -f /opt/tctcl-platform/compose.yaml ps
docker compose --env-file /var/lib/tctcl-platform/.env -f /opt/tctcl-platform/compose.yaml logs app
```

`--env-file` is not optional: the compose file has no defaults for `DOMAIN`,
`STATE_DIR`, `POSTGRES_PASSWORD`, `TCTCL_IMAGE`, `TCTCL_WORKSPACE_IMAGE`,
`TCTCL_CIPHERGATE_IMAGE` or `CIPHERGATE_TOKEN`, and refuses to come up without
them.

## The app does not answer

1. `ps` — is `app` up? Is `postgres` healthy? Is `ciphergate` up?
2. `logs app` — look for `Invalid environment configuration:` at the top. The
   backend validates its whole environment at startup and refuses to boot with
   one line per problem.
3. From inside the container, the health route:

```bash
docker compose --env-file /var/lib/tctcl-platform/.env \
  -f /opt/tctcl-platform/compose.yaml exec -T app \
  node -e "fetch('http://127.0.0.1:8080/health').then(r => r.text().then(t => console.log(r.status, t)))"
```

`GET /health` is public and answers `{ status, uptime, timestamp }` — nothing
beyond "up". The installer itself waits two minutes for exactly this.

## Certificates do not issue

- Does the domain's A/AAAA record point at this host? Traefik asks for a
  certificate for the hostname in `DOMAIN`, and nothing else.
- Is 443 open? Issuance uses the TLS-ALPN challenge, so 443 alone is enough — a
  wrong port 80 forward cannot block it.
- `logs traefik` and inspect `${STATE_DIR}/traefik/acme.json`. Traefik writes that
  file at 0600 and refuses to start if the mode is wider, so never `chmod` it.
- A stale `acme.json` from another hostname keeps failing. Removing it discards
  every certificate Traefik holds and forces re-issuance.

## "No OpenCode Go key reaches this agent"

The run was refused with `409 AGENT_NO_KEY`. Two things were never done:

1. **Settings → Credentials → OpenCode Go API keys** — add the key. It is checked
   against the provider's usage endpoint before it is stored, so an invalid key
   (`401`) or one the plan does not cover (`403`) is reported there, not here.
2. **Workspace → Providers** — tick that key, and allow the model.

The General workspace is the exception: it reaches every stored key and every
model. A workspace created by hand starts empty.

Related refusals:

| Code | Means |
| --- | --- |
| `AGENT_KEY_NOT_LINKED` | the agent names a key this workspace does not link |
| `AGENT_MODEL_UNKNOWN` | the model is not one OpenCode Go serves |
| `AGENT_MODEL_NOT_ALLOWED` | the model is served, but this workspace does not allow it |
| `CAPABILITY_NOT_ALLOWED` | a tool, skill, prompt or MCP selection exceeds the workspace's ceiling |

## Sign-in problems

- `429 auth.too_many_attempts` — ten failed sign-ins from one address in fifteen
  minutes. Wait for `Retry-After`; the counter is in memory, so restarting `app`
  clears it.
- `400 auth.invalid_password` — passwords are 12 to 200 characters.
- No login screen at all — the install is in single-user mode. Either the
  installer's first-admin step never ran (`first-run-credentials` missing, logs
  from `install.sh`), or the install predates it. `bootstrap-admin.js` is the only
  way out.
- `401 auth.pending` on everything — the session is half-signed-in: initial
  password, 2FA setup, or a 2FA code. Finish that step.

## A terminal will not open

| Symptom | Cause |
| --- | --- |
| `409 ENVIRONMENT_STOPPED` | the workspace's container is not running |
| `409 TERMINAL_LIMIT_REACHED` | `TERMINAL_MAX_SESSIONS` (default 8) sessions already exist |
| `409 TERMINAL_BUSY` / close code `4409` | another client is attached; one client per session |
| close code `4404` | the session is gone — the backend restarted, sessions are in memory. List again and create a new one. |

The default workspace runs on the host with no container, so it has no terminal
in a container.

## Secrets store

- The app will not start and `logs app` mentions CipherGate: `CIPHERGATE_URL` and
  `CIPHERGATE_TOKEN` are both-or-neither, and a half-configured store is a startup
  failure.
- The store will not start: check ownership of `${STATE_DIR}/ciphergate` — the
  service runs as `1000:1000` and the installer chowns the directory to match.
  Change both or neither.
- A secret cannot be decrypted: `gateway.key` does not match `gateway.db`. There
  is no re-encryption, so the matching keyfile is the only answer.
- Rotate the backend's reader key with `gateway consumer rotate-key tctcl-backend`
  inside the `ciphergate` service, then write the new value into `.env` as
  `CIPHERGATE_TOKEN` and `restart app`.

## Updates

- The sidebar says nothing about updates: the check is a GitHub request every
  `UPDATE_CHECK_INTERVAL_MS` (default 15 minutes). A staging install and a
  checkout report `available: null` on purpose — a moving tag or a missing version
  makes the comparison meaningless.
- `GET /updates` returns the last answer without touching the network;
  `POST /updates` forces a check.
- Nothing updates itself. The socket is installed
  (`systemctl status tctcl-updater.socket`), the backend has no client for it, and
  `install.sh --version X.Y.Z` on the host is the way to upgrade
  ([Upgrading](Upgrading)).

## Docker errors from the backend

The backend reaches Docker only through `socket-proxy-rw`. `403` from it means an
endpoint is off in `deploy/compose.yaml` — containers, exec, images, volumes,
networks, info and events are on; swarm, secrets, configs, plugins, nodes and the
system endpoints are not. A `504` from Traefik after a configuration change
usually means the router matched a network Traefik cannot reach; the compose file
pins `--providers.docker.network=tctcl-edge` for exactly that reason.
