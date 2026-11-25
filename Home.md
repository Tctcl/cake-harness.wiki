# tctcl-platform

A self-hosted agent platform: an agent you chat with in the browser, backed by a
long-running service, its own Postgres, a secrets store and disposable
development containers. One install is one compose stack on one Linux host, with
its own domain and its own Let's Encrypt certificate. Configuration lives in
files on that host; there is no vendor account and nothing to sign up for beyond
an OpenCode Go API key.

It is early software and every API in it is expected to change.

## What works today

Installed by `deploy/install.sh` and running as the stack in `deploy/compose.yaml`:

- **Install and upgrade** from two channels: `production` pins a release tag,
  `staging` follows every push to `main`. One script installs Docker, writes
  state, initialises the secrets store, starts the stack and creates the first
  admin account.
- **Sign-in** with a cookie session, `scrypt` password hashing, a per-IP login
  throttle and an optional TOTP second factor. The installer creates the single
  admin account.
- **Workspaces and agents.** A workspace owns a container and puts ceilings on
  what its agents may use; an agent is a profile (model, key, thinking level,
  system prompt, instructions).
- **Conversations** that are durable in Postgres and streamed to the browser,
  with a transcript, tool trace and per-conversation usage totals.
- **Provider credentials.** You add an OpenCode Go key in Settings, it is checked
  against the provider's usage endpoint before it is stored, the models it serves
  are loaded, and each workspace links the keys and allows the models it may
  spend.
- **Environments and terminals.** A workspace gets a development container from
  the workspace image, and a terminal in the browser is a PTY inside that
  container (`docker exec`, websocket).
- **Secrets store.** CipherGate holds the credentials the stack uses at run time;
  the secrets network is internal and only the backend joins it.
- **Update awareness.** The backend asks GitHub for the newest release every 15
  minutes and the sidebar shows whether this install is behind. It only tells
  you; it does not update anything.

## What does not work yet

From `docs/deferred.md`, plainly:

- An agent's **tools, MCP servers, skills and prompts are stored but not used** by
  a run. They are saved, the workspace manager shows them, and the harness never
  reads them.
- A conversation's **tools do not execute in the workspace container**. The
  harness runs inside the backend with no tools.
- **MCP credentials are never resolved at run time** — the rows exist, one caller
  reads the store, and it is not a run.
- **Only one account.** Per-request ownership is not implemented: `PUT /settings`
  refuses `{"singleUser": false}` and `POST /users` refuses every new account
  (`409 auth.accounts_pending`).
- **No attachments** in a conversation, no model selector in the composer, no
  thread delete or archival in the UI.
- **The backend cannot update its own host.** The update socket is installed and
  nothing writes to it.
- **No backups and no restore.** `pg_dump` is the unit of restore; nothing runs it
  for you.
- **The Docker API is still root-equivalent.** The socket proxies narrow the
  surface; they are not an isolation boundary.
- No coverage threshold and no formatter.

## Index

- [Requirements](Requirements) — what the host must be.
- [Install](Install) — the install paths, the flags, and what the script does.
- [Upgrading](Upgrading) — re-running the installer, and why rollback means a dump.
- [Architecture](Architecture) — the stack, the networks, the state directory.
- [First-steps](First-steps) — sign in, add a key, make a workspace, chat.
- [Accounts-and-security](Accounts-and-security) — sessions, throttle, second factor, secrets.
- [Configuration](Configuration) — every environment variable and its default.
- [Troubleshooting](Troubleshooting) — the checks that answer most questions.
