# First steps

After [Install](Install), with DNS pointed at the host and 443 open. The URL is
`https://<your domain>`.

## 1. Sign in

Take the admin username and password from
`/var/lib/tctcl-platform/first-run-credentials` (root only), then delete that
file once they are in your password manager. The installer created exactly this
one account.

A fresh install that has not been through that step is in single-user mode: no
login screen, every request is the seeded owner holding every permission. That is
no state for a public address, which is why the installer turns sign-in on.

## 2. Add an OpenCode Go key

**Settings → Credentials** (the key icon). Two kinds:

- **OpenCode Go API keys** — the key that pays for model calls.
- **MCP auth keys** — stored for MCP servers.

Paste the key and save. It is proved against
`https://opencode.ai/inference/go/v1/usage` *before anything is written*: an
invalid key answers `401`, a key the plan does not cover answers `403`, and
either is reported instead of stored. Once accepted, the models the key serves
are loaded from the provider's `/models` endpoint and cached.

Keys are sealed with the `SECRET_KEY`-derived key before they reach the database.

## 3. Workspaces

The **General** workspace exists from the first boot and reaches everything: every
credential the owner stores and every model. New workspaces start empty and need
their keys and models allowed explicitly.

Create one with **New workspace…** in the sidebar. Creating a workspace also
creates its container's row and its first agent ("Assistant").

## 4. Link keys and allow models

Open the workspace → **Providers** tab.

- **Keys** — tick each stored OpenCode Go key this workspace may spend. A
  workspace's usable models are the union of what its linked keys offer.
- **Models** — allow the models the workspace's agents may pick, or tick **Allow
  every model**.

Nothing about the credential is copied into the workspace, so rotating a key in
Settings rotates it everywhere. Removing a key stops its models from being
selectable, and an agent that is still configured with one is refused at run
start with `AGENT_KEY_NOT_LINKED` / `AGENT_NO_KEY` rather than silently falling
back.

## 5. Agents

Workspace → **Agents** tab. An agent is a profile:

| Field | Meaning |
| --- | --- |
| Name, Description | what it is called |
| Model | one of the models the workspace allows (blank means the default, `deepseek-v4.1-flash`) |
| Key | the store key it is paid by, or "workspace default key" |
| Thinking | `off`, `low`, `medium`, `high`, `xhigh`, `max` |
| System prompt | prepended to the conversation |
| Instructions | the agent's standing instructions |

The backend refuses settings an agent could never run with, at the moment they
are saved: a key the workspace does not link (`AGENT_KEY_NOT_LINKED`), a model
OpenCode Go does not serve (`AGENT_MODEL_UNKNOWN`), or a model the workspace does
not allow (`AGENT_MODEL_NOT_ALLOWED`).

Editing an agent applies to the conversations it already has **from their next
message on** — the harness is reopened with the new settings, and the transcript
is not rewritten. If no key reaches the agent at all, the first message answers
**"No OpenCode Go key reaches this agent. Add one in Settings → Credentials, then
link it on the workspace's Providers tab."**

## 6. Start a conversation

Press **+** on the workspace in the sidebar. One agent and it starts
immediately; several and a picker asks which should answer (it shows each
agent's model and thinking level). Enter sends, Shift+Enter breaks the line. The
topbar renames the conversation; the transcript, tool calls and usage totals are
on the right panel.

Conversations are durable in Postgres, so a reload rejoins the same thread.

## 7. Environments and terminals

The workspace's **Environment** tab shows the container it owns; the image is the
only field that is yours to set today. The default workspace is the exception: it
runs on the host with no container.

A terminal in the browser is a real PTY inside the workspace's container —
`docker exec` with a TTY, the container's own shell and user. Closing the panel
does not kill a running build; reattaching replays the scrollback. One client per
session: a second attach is refused (`409 TERMINAL_BUSY`), so two tabs mean two
sessions. Sessions are in memory, so a backend restart ends them all.

Limits (see [Configuration](Configuration)): 8 sessions per environment,
256 KiB of replayed scrollback, and an unattached session is reaped after 30
minutes.

SSH is implemented in the image (`apps/agent/Dockerfile`, public keys only,
TCP forwarding allowed), but the platform does not publish the port yet:
`GET /environments/:id/ssh` reports `null` when no mapping exists rather than
printing a command nobody can run.

## What the other tabs are, for now

**Tools**, **Skills**, **Prompts** and **MCP** are stored and shown — the catalog,
the workspace's ceiling and each agent's selection are real rows, and the backend
enforces that a selection stays inside the ceiling (`400 CAPABILITY_NOT_ALLOWED`).
**No run reads them.** The harness opens with its default tool set and never asks
for a grant (`docs/deferred.md`, item 2). Filling them in changes nothing about
what an agent does today.
