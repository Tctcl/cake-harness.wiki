# Architecture

Six services in one compose file (`deploy/compose.yaml`), one domain, one host.

```text
                       :80/:443
                          |
                    +-----------+
     internet ----->|  traefik  |---- edge (tctcl-edge) ---- app:8080
                    +-----------+                          (Fastify + SPA)
                          |                                   |  |  |
                       api-ro                                |  |  +-- secrets -- ciphergate
                          |                                   |  |               (internal)
                  socket-proxy-ro                             |  +----- workspaces (tctcl-workspaces)
                  (GET only)                                  |            -> app only
                                                          db  |     |         |
                                                (internal)----+  api-rw        -> workspace containers
                                                                  |
                                                          socket-proxy-rw
                                                          (containers, exec, POST)
                                                                  |
                                                          /var/run/docker.sock
```

## Services

| Service | Image | Role |
| --- | --- | --- |
| `traefik` | `traefik:v3.6` | The only thing on the host's ports 80 and 443. TLS terminates here. |
| `socket-proxy-ro` | `tecnativa/docker-socket-proxy` | Traefik's view of Docker: containers, networks, info, events. `POST` off. |
| `socket-proxy-rw` | `tecnativa/docker-socket-proxy` | The backend's view: containers, exec, images, volumes, networks, info, events; `POST` on; start/stop/restart. |
| `postgres` | `postgres:18-alpine` | The durable log and the platform tables. |
| `ciphergate` | `${TCTCL_CIPHERGATE_IMAGE}` | The secrets store. REST API on 8400; the browser UI listener is off. |
| `app` | `${TCTCL_IMAGE}` | Fastify serving the compiled SPA on one origin. |

### Traefik

- Routes come from labels on containers Traefik is allowed to see
  (`--providers.docker.exposedByDefault=false`), through the read-only proxy.
- `--providers.docker.network=tctcl-edge` is the real Docker network name, not
  the compose key — compose would call it `tctcl_edge`, and a mismatch picks a
  network Traefik cannot reach (a 504).
- Port 80 redirects to https. The certificate resolver `le` uses
  `--certificatesresolvers.le.acme.tlschallenge=true` (TLS-ALPN, port 443 only).
- `acme.json` lives at `${STATE_DIR}/traefik/acme.json`. Traefik writes it at
  0600 and refuses to start if the mode is wider, which is why the directory is
  mounted rather than a pre-created file.

### The two socket proxies

Nothing else mounts `/var/run/docker.sock`. Each proxy sits on a private network
only its one consumer joins, and neither is on `edge`, so a workspace container
cannot reach the Docker API even if it learns the address. Swarm, secrets,
configs, plugins, nodes and system endpoints are off on both.

An endpoint filter keeps accidental and unrelated API use out of reach. It is
**not** an isolation boundary: a container created with `--privileged` is host
root, and the read-write proxy allows container creation by design. Rootless
Docker is the only real fix and is not in scope.

### Postgres

The one named volume, `tctcl_postgres-data`, mounted at `/var/lib/postgresql`
(postgres:18 keeps a major-version directory there and refuses the old
`/var/lib/postgresql/data` path). Nobody reads inside the volume; `pg_dump` is
the copy of record.

### CipherGate

Runs as uid 1000 (the bind-mounted `ciphergate/` directory is chowned by the
installer to `1000:1000`), `GATEWAY_UI_ENABLED=false`. `gateway.key` encrypts
`gateway.db`, so the keyfile is the root of trust for every stored value.
Rotating it re-encrypts nothing, which is why nothing rotates it automatically.

### The app

The product image is Fastify serving the built SPA from one origin
(`FRONTEND_DIR=/app/public`, `HOST=0.0.0.0`, `PORT=8080`, all from the image).
No reverse proxy in front of it, no CORS configuration, no second route table.
Traefik routes `Host(${DOMAIN})` on `websecure` with certresolver `le` to port
8080.

## Networks and why

| Network | Docker name | Members | Why |
| --- | --- | --- | --- |
| `edge` | `tctcl-edge` | traefik, app | Named explicitly because Traefik looks the network up by its Docker name. |
| `db` | `<project>_db` | postgres, app | `internal: true` — it cannot reach the internet. |
| `api-ro` | `<project>_api-ro` | traefik, socket-proxy-ro | Only Traefik talks to it. |
| `api-rw` | `<project>_api-rw` | app, socket-proxy-rw | Only the backend talks to it. |
| `workspaces` | `tctcl-workspaces` | app, workspace containers | Named explicitly because the backend passes the name to Docker when it creates a container — it must be the same string from one run to the next. A workspace reaches `app` here and nothing else. |
| `secrets` | `<project>_secrets` | app, ciphergate | `internal: true`. No workspace is on it, so a container cannot reach the store. |

The backend tells each container it creates which network to join and where the
backend is: `WORKSPACE_NETWORK=tctcl-workspaces` and
`WORKSPACE_BACKEND_URL=http://app:8080`. Both are set in compose together — the
backend refuses to start with only one.

## State directories

```text
/opt/tctcl-platform/            replaced on every upgrade
  compose.yaml  install.sh  updater.sh
  tctcl-updater.socket  tctcl-updater@.service
  .env.example                  the shape, not a source of values

/var/lib/tctcl-platform/        never touched by an upgrade
  .env                          generated once, 0600, never regenerated
  traefik/acme.json             Let's Encrypt state, 0600
  ciphergate/gateway.db         the secrets store's SQLite database
  ciphergate/gateway.key        its keyfile: the root of trust
  workspaces/<id>/              one directory per workspace container
  backups/
  updater.log                   installer output, appended per update
  first-run-credentials         first admin password + CipherGate admin key, root only
```

`/run/tctcl/` holds the update socket: root:`tctcl-updater`, 0660.

## The update socket

Installed and enabled by the installer; **nothing in the backend writes to it
yet** (`docs/deferred.md`, item 14).

```text
/run/tctcl/updater.sock     root:tctcl-updater, 0660, systemd Accept=yes

in:   UPDATE 1.2.3
out:  START 1.2.3
      <installer output>
      OK 1.2.3        or        ERR install failed, see /var/lib/tctcl-platform/updater.log
```

`tctcl-updater.socket` owns the listener, so no process idles between updates.
Each connection is handed to one instance of `tctcl-updater@.service`, which runs
`updater.sh` with stdin and stdout bound to the connection. The handler validates
the version as strict semver before it reaches a root command line, takes a lock
so two requests cannot race, and runs `install.sh --version` with its output
tee'd to `updater.log`.

The design exists because the frontend will later trigger updates and the backend
must cause a privileged operation on its own host. It does that with neither
Docker nor SSH keys: it would write one line to a Unix socket. When that lands,
the backend container will need `/run/tctcl` mounted and gid 1001.

## Images

Three images, published to GHCR by `.github/workflows/images.yml`, linux/amd64
only:

```text
ghcr.io/tctcl/tlabs-platform               product image: Fastify + the built SPA
ghcr.io/tctcl/tlabs-platform/workspace     the environment image apps/agent/Dockerfile builds
ghcr.io/tctcl/tlabs-platform/ciphergate    the secrets store, from a pinned upstream commit
```

| channel | tag | built from |
| --- | --- | --- |
| production | `X.Y.Z`, `X.Y` | the release tag, after the gates |
| staging | `staging` | every push to `main` |
| dev | none | your checkout, `pnpm dev` |

`latest` is a moving pointer to the newest release; the installer resolves it to
a concrete `X.Y.Z` so a production install does not drift.
