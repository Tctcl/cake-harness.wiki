# Accounts and security

Two documents cover this in full: `docs/auth.md` (sign-in, sessions, second
factor, permissions) and `docs/deployment.md` (secrets, Docker access). This page
is the operator's view.

## Single-user mode, and the one account an install gets

A fresh install boots with `app_settings.single_user = true`. In that mode:

- no cookie is read, no session created or expired;
- every request is the seeded owner row
  (`00000000-0000-4000-8000-000000000001`) holding **every** permission;
- `/auth/*` answers `404`, and so do the user, role and settings-management
  routes — not merely hidden in the client.

`GET /settings/public` is the one unauthenticated read, because the client cannot
decide whether to draw a login screen before it knows whether the install has
accounts.

**The installer turns it off once, for the owner alone**, by running
`node dist/bootstrap-admin.js <username>` inside the app container with a
generated password on stdin. That gives the seeded owner a username, the `admin`
role and a password, and sets `single_user` to `false`. An owner that already has
a password is left alone (`exists`), so a re-run never resets it.

## There is no second account yet

Ownership is not per request: workspaces, agents, threads and environments all
resolve to the seeded owner. A second account would see the first one's material,
so it is refused on purpose:

- `PUT /settings` refuses `{"singleUser": false}` — `409 auth.accounts_pending`
- `POST /users` refuses every new account — `409 auth.accounts_pending`

The model underneath (roles, permissions, sessions, TOTP) is built; closing the
gap is threading the actor's id through the handlers
(`docs/deferred.md`, item 7).

## Sessions

| | |
| --- | --- |
| Cookie | `tctcl_session`, `HttpOnly`, `SameSite=Lax`, `Path=/`, `Secure` when `TRUST_PROXY=true` and the request is https |
| Token | 32 random bytes, base64url; only its SHA-256 is stored |
| Lifetime | 30 days, sliding — `last_seen_at` written at most once a minute |
| Ends | logout, password change, role change, disable, reset, or either direction of the single-user switch |

Passwords are hashed with `scrypt` from `node:crypto`, with a per-password salt
and a `timingSafeEqual` comparison. A wrong username and a wrong password answer
identically and take as long — an unknown username is checked against a throwaway
hash.

**Passwords are 12 to 200 characters.** Anything else answers
`400 auth.invalid_password`.

The production compose file sets `TRUST_PROXY=true` because Traefik is in front;
without it the cookie is never `Secure` behind TLS.

## Sign-in throttle

Ten failed sign-ins from one address within fifteen minutes answer
`429 auth.too_many_attempts` with `Retry-After` until the window passes
(`apps/backend/src/auth/login-throttle.ts`). The counter is in memory — one
process serves an install, so a restart clears it.

The address is the one Fastify resolves, which is the client's own only because
`TRUST_PROXY=true` makes it believe `X-Forwarded-For`. Behind a proxy with that
unset, every client shares one bucket.

## Second factor

TOTP (RFC 6238, `otpauth`), 6 digits, 30-second period, one step of drift.
**Settings → Account** sets it up and turns it off: the setup call answers a
base32 secret and an `otpauth://` URI, and the account is only protected once a
code from it comes back. Turning it off requires the password. A user manages
their own second factor; there is no admin reset in the UI — an admin reset
(`POST /users/:id/reset`) is the only account recovery and it clears the secret,
sets a new password and drops every session.

The TOTP secret is sealed with AES-256-GCM under `SECRET_KEY`, so a database dump
on its own is not a second factor as well.

Half-signed-in sessions (`authenticated_at IS NULL`) can reach only the routes
that finish signing in — initial password, 2FA setup/enable, 2FA verify;
everything else answers `401 auth.pending`.

## Permissions

`(role ∪ granted overrides) \ denied overrides`. A deny beats a grant from the
same role. Two seeded roles: `admin` (`grants_all`) and `member` (the three
`.create` permissions). Roles are read-only over HTTP for now.

The names are in `apps/backend/src/auth/permissions.ts`. Enforced today on
`POST /updates`, `POST /workspaces`, `POST /workspaces/:id/agents`,
`POST /environments`, and — checked in the handler — `/settings`, `/users`,
`/roles`. Every other route is signed-in only.

Rules that protect the install from itself:

- `SECRET_KEY` is required in production and must never be regenerated: a new key
  cannot open what the old one sealed, so every enrolled authenticator and every
  stored provider key becomes unreadable.
- The last admin cannot be demoted, disabled or deleted (`409 auth.last_admin`).
- You cannot disable yourself, change your own role, or reset your own password.

## Secrets

Every credential the stack needs at run time — workspace GitHub tokens, npm
tokens, MCP API keys, per-workspace environment values — comes out of CipherGate,
not out of `.env`. `.env` keeps the bootstrap only: the Postgres password and the
reader key that opens the store.

- The `secrets` network is `internal: true` and only the backend joins it, so no
  workspace can reach the store even if it learns the address.
- Nothing is published on the host; the store's UI listener is off.
- `ciphergate/gateway.key` is the root of trust: whoever reads it reads every
  secret in the store. Rotating it does not re-encrypt anything, which is why
  nothing rotates it automatically.
- The store keeps no copy of its **admin key**. The installer writes it once to
  `first-run-credentials`; if that is lost it is a key-rotation problem, not a
  reinstall.

**Back up the keyfile separately from the database.** Both in one place is one
leak away from handing over everything.

Rotate the backend's reader key with:

```bash
docker compose --env-file /var/lib/tctcl-platform/.env \
  -f /opt/tctcl-platform/compose.yaml exec ciphergate \
  gateway consumer rotate-key tctcl-backend
```

and write the new key into `/var/lib/tctcl-platform/.env` as `CIPHERGATE_TOKEN`.

## Docker access is root-equivalent

Nothing mounts `/var/run/docker.sock` except the two socket proxies. The
read-write one serves the backend and allows container creation by design, so
anyone who can reach the backend API can still escape to the host with a
privileged container. Neither proxy is on `edge`, so a workspace container cannot
reach the Docker API.

This is an endpoint filter, not an isolation boundary. Rootless Docker is the only
real fix and it is not implemented (`docs/deferred.md`, item 16).
