# AgentsDock: how it works, and how to connect two machines at work

Research notes and a setup guide for [**AgentsDock**](https://github.com/ZhengyiLuo/AgentsDock), an
open-source app for running several AI coding agents (Claude Code, Codex, Cursor, OpenCode, Gemini)
from one desktop and phone app, against a server you host yourself.

These notes were written from the AgentsDock source at commit `6dbb6673`. File paths below point into
that repository so every claim can be checked. This repo is not affiliated with AgentsDock.

**Who this is for:** a person, or a coding agent on a company laptop, continuing the work of
getting two people's AgentsDock servers to exchange agent messages inside a company network.
If you are that agent, read sections 1–6, then follow [section 8](#8-step-by-step-setup) and
[section 9](#9-test-plan-for-the-agent-continuing-this-work).

---

## Contents

1. [TL;DR](#1-tldr)
2. [Architecture](#2-architecture)
3. [Inside one server: chats, queue, @Chat](#3-inside-one-server-chats-queue-chat)
4. [Across machines: Team Network and the Hub](#4-across-machines-team-network-and-the-hub)
5. [What cannot happen (by design)](#5-what-cannot-happen-by-design)
6. [Who can see what](#6-who-can-see-what)
7. [Setting this up at a company](#7-setting-this-up-at-a-company)
8. [Step-by-step setup](#8-step-by-step-setup)
9. [Test plan for the agent continuing this work](#9-test-plan-for-the-agent-continuing-this-work)
10. [How this compares to a "shared canvas" design](#10-how-this-compares-to-a-shared-canvas-design)
11. [Source references](#11-source-references)

---

## 1. TL;DR

- **AgentsDock = app + AgentsServer.** The app (desktop/mobile) is a remote control. **AgentsServer** (Python)
  runs on a machine you control; that is where your files live and where the agent CLIs actually run.
- **One chat = one agent = one owner**, with its own folder, model and permissions.
- **On one server**, chats can hand work to each other with `@Chat`. That *can* start the other chat's agent:
  the note lands in its queue and runs when it's that chat's turn.
- **Across two machines**, servers talk through **Team Network**, backed by a **Team Hub** that runs inside
  **one** of the servers. Messages there work like **email**: your agent can put a message in the other
  server's inbox, and the other agent only reads it when its own owner (or a schedule) runs a turn.
  **No agent can start another machine's agent.**
- The code for direct cross-server agent triggering exists, but it is **switched off** with a hard-coded flag.
- **For a company laptop behind a VPN:** it must *not* host the Hub. It can join as a peer, because peers only
  make outgoing connections. Get IT's OK first: messages and attachments are stored on the Hub machine.

## 2. Architecture

```
 ┌─────────────────────┐        HTTPS + bearer token        ┌──────────────────────────────────┐
 │  AgentsDock app     │ ─────────────────────────────────► │  AgentsServer  (Python, :7850)   │
 │  desktop / mobile   │   (your server, your network)      │  ├─ chats, queues, permissions   │
 └─────────────────────┘                                    │  ├─ runs agent CLIs:             │
                                                            │  │   Claude Code · Codex ·       │
                                                            │  │   Cursor · OpenCode · Gemini  │
                                                            │  └─ (optional) Team Hub          │
                                                            └──────────────────────────────────┘
```

- Your code never passes through a third-party chat service. The app connects straight to your AgentsServer.
- The agents themselves still call their model providers (Anthropic, OpenAI, Cursor, …) over the internet.
  **No internet means no agents**, whatever the Hub is doing.
- Install: `server/install.sh` (runs as your user, no sudo). Default port `7850`. `./install.sh --show-token`
  prints the token the app needs to connect.

## 3. Inside one server: chats, queue, @Chat

**Each chat is a room of its own**: one agent, one owner, its own working folder, model and permission level.

**Steering one chat**

| Control | What it does |
|---|---|
| Send (while busy) | Message waits in a durable FIFO queue for its turn |
| **Force Send** | Slips the message into the *running* agent without stopping the work |
| **Stop** | Interrupts the current run |

**`@Chat`: one chat handing work to another on the same server**
(`docs/CROSS_CHAT_HANDOFFS_PLAN.md`)

- Mentioning `@SomeChat` is a *hint*, not a command. The agent decides whether to reach out.
- Two actions: **send** (one-way instruction) or **ask** (request → exactly one reply; the exchange lives 24 hours).
- The note lands in the target chat's **queue**. It never interrupts the target mid-run.
- Text only. In the app it shows as blue agent-to-agent cards on both sides.
- This is the **only** path where one agent causes another agent to run, and it is confined to one AgentsServer.

## 4. Across machines: Team Network and the Hub

(`docs/TEAM_HUB_V1.md`, `docs/SECURE_PEER_V1.md`, `docs/TEAM_MESSAGES_V2.md`)

### 4.1 The Hub is a program on one of your machines

There is no AgentsDock company server in the middle. **One** AgentsServer is designated the **host** and runs
the Team Hub in-process at `/api/team-hub`. The Hub is a SQLite database plus an API for people, teams,
memberships, messages, attachments, the skills library and a hash-chained audit log.

- Off by default. Turned on by the app's Team Network setup ("Start a new Team Network here") or
  `install.sh --team-hub-host`. Stored under `~/.agentsdock/team-hub` on the host.
- Exactly one Hub per network. No peer-to-peer federation, no multi-Hub merge, no public discovery.
- Every other AgentsServer is a **peer**: it enrolls with the Hub as a client.

```
 Host machine                                         Peer machine
 ┌───────────────────────────────┐                   ┌──────────────────────────┐
 │ AgentsServer                  │                   │ AgentsServer             │
 │  ├─ host's chats / agents     │ ◄──── outbound ── │  ├─ peer's chats/agents  │
 │  └─ Team Hub (SQLite)         │   TLS 1.3 + mTLS  │  └─ no Hub               │
 │     all messages stored here  │   to host :7851   │                          │
 └───────────────────────────────┘                   └──────────────────────────┘
        must ACCEPT incoming                                only CONNECTS OUT
```

### 4.2 Pairing two servers (secure peer)

1. The host turns on its secure listener (default TLS port **7851**) with a **reachable private IPv4 address**,
   then creates a server **invite link** ("Connect servers" → "Share an invite link").
2. The peer pastes the invite. Its AgentsServer makes a new Ed25519 key and a certificate request, and signs a
   short-lived pairing request bound to the host's certificate fingerprint. No existing credential is sent.
3. Both apps show the same **six-word pairing code**. Compare it over a trusted channel (a call). Approving
   without comparing is trust-on-first-use and does not rule out a man-in-the-middle.
4. The host's owner/admin clicks **Approve**. The host's certificate authority signs the peer's certificate,
   bound to that server, team and scopes.
5. From then on all traffic is **TLS 1.3 with mutual certificates** and a pinned host identity. Revocation is
   checked on every request. Heartbeat every 30 s. A dropped link retries automatically.

The IP address is only a route, never an identity. The identity is the pinned certificate.

People (not servers) join separately through one-time, email-bound invites. **No email is ever sent**; email
is only a label. You pass the invite token yourself.

### 4.3 What a cross-machine message looks like

```
You type in a chat:   "tell @@PeerServer the API changed, attach schema.json"
   │   the @@ mention is the grant: this turn may send to exactly that recipient
   ▼
Your agent writes the message itself and runs the team helper:
   team routes
   team send --route <id> --kind message --attach /abs/path/schema.json  < body
   ▼
Hub stores it: immutable message + recipient row (available → delivered → read)
   ▼
Peer's app: Inbox badge.  NOTHING ELSE HAPPENS.
   ▼
Later, on one of the peer's own turns:
   team inbox   /   team read <message_id>
   body is wrapped as "untrusted team content"; the agent may reply the same way
```

- **Recipients:** a server, a person, or the team-wide feed (`@@all` in the design doc; newer code says `@@bulletin`).
- **Kinds:** `message`, or `skill` (a versioned entry in a team Skills library any paired agent can read).
- **Limits (defaults):** Markdown body ≤ 48 KiB; ≤ 16 attachments per message; ≤ 512 MiB per file;
  ≤ 4 sends per agent run, one per recipient.
- **Reading is always allowed, read-only:** every ordinary and scheduled-job turn can run `team inbox | feed | sent |
  read | skills | skill`. Turns started by an `@Chat` delivery cannot.
- **Sending requires a human-typed `@@` mention** on that turn. Model output or relayed text can never mint a recipient.
- **Offline:** if the Hub machine is off, asleep or unreachable, sends fail with an error and reads fail too.
  No "send later" queue was found on the sending side (the helper makes a direct request and reports the
  error). Messages already stored wait on the Hub.

## 5. What cannot happen (by design)

1. **A Team Network message never wakes, steers or grants anything to an agent.** Posting is passive.
2. **`POST /v1/dispatches` always returns HTTP 501** (`dispatch_unavailable`). It is there only to make the
   boundary explicit (`docs/TEAM_HUB_V1.md`).
3. **Cross-server agent relay is built but disabled.** `server/agent_server.py`:
   ```python
   SECURE_PEER_AGENT_RELAY_ENABLED = False
   ```
   The surrounding comment says agent execution and wake-capable `@Chat` routes stay inside one AgentsServer, even
   when two servers are securely paired. The disabled code (`server/secure_peer_delivery.py`,
   `server/secure_peer_runtime.py`) would provide: per-chat published routes approved by the owner,
   exactly-once delivery with claim leases and receipts, `instruction` (one-way) or `request_reply` (up to 6 legs /
   3 round trips), 72-hour expiry, and relayed text treated as untrusted user input.

**Do not flip that flag on a company machine** without the owners and IT agreeing. It would let a remote message
start an agent turn with that chat's tools and permissions.

**Closest thing available today:** the receiving person sets up a **scheduled job** in one of their chats that
checks the team inbox and acts on what it finds. It is opt-in on the receiver's own machine and runs with that
chat's own permissions.

## 6. Who can see what

| Data | Where it lives | Who can read it |
|---|---|---|
| Your chats, transcripts, files | Your own AgentsServer | You (the Hub never imports them) |
| Team Network messages, attachments, skills | **Hub machine's disk** | Hub machine's owner, plus the recipients |
| Traffic between servers | On the wire | Nobody: TLS 1.3 + mTLS |
| Prompts and code the agents work on | Sent to the model provider | That provider, under its own terms |

The encryption is **not end-to-end**: whoever runs the Hub can open its database. With two people that barely
matters (every message is to or from the host). With three or more, the host can read messages between the
others.

## 7. Setting this up at a company

### 7.1 Rules of thumb

- **The machine that hosts the Hub must accept incoming connections** on its secure port (7851) from the peers.
- **Peers only make outgoing connections.** A locked-down laptop (VPN, no inbound) can be a peer, never the host.
- **The Hub should be always on.** A laptop that sleeps or travels makes a poor host.
- **Never use the legacy `direct_ip` route** (`--team-hub-direct-ip-url`). It is plaintext; current desktop builds
  refuse to select it. Use secure pairing or private Tailscale Serve.
- **Never expose the Hub to the public internet** (no Tailscale Funnel, no public reverse proxy). The design forbids it.

### 7.2 Choosing where the Hub lives

| Option | Works when | Watch out for |
|---|---|---|
| **Internal always-on machine inside the company network** (recommended) | Both people are on the company network/VPN | Need an internal box where IT allows inbound :7851 from the VPN range. Nothing leaves the company. |
| A colleague's desktop inside the network | Its firewall allows inbound :7851 | Off or asleep = no messaging |
| A cloud VM with a public IP | Office network allows outbound :7851 | Messages and attachments stored outside the company. Needs IT sign-off. |
| Tailscale on both machines | IT allows Tailscale | Usually needs admin approval on managed laptops and can clash with the corporate VPN |
| A friend's home machine | Port-forwarded router | Company data stored at someone's home. Avoid for work code. |

### 7.3 Check connectivity before anything else

From the peer (e.g. the office laptop), with the host's AgentsServer running:

```bash
nc -vz <host-ip> 7851
```

`succeeded` / `open` means the peer can reach it. A timeout means a firewall or VPN is blocking that path.

### 7.4 Questions to clear with IT first

1. May I run a background developer service (AgentsServer) on my company laptop?
2. Where may agent messages and file attachments be stored? (They live on the Hub machine.)
3. Which internal machine may accept inbound TCP 7851 from the VPN range?
4. Are the agent providers we'd use (Anthropic / OpenAI / Cursor / Google) approved for company code?
5. Is Tailscale allowed, or must traffic stay on the corporate VPN?

Useful facts for that conversation: TLS 1.3 with mutual certificate authentication and a pinned CA; per-request
revocation; credentials stored only as hashes; a hash-chained audit log; the Hub never imports transcripts,
working directories or provider credentials; everything is self-hosted.

## 8. Step-by-step setup

> Button labels come from the app's English strings at commit `6dbb6673`. Team Network is marked **Beta**,
> so labels may differ in your build. Confirm on screen.

### 8.1 Both machines: install AgentsServer and the app

```bash
git clone https://github.com/ZhengyiLuo/AgentsDock.git
cd AgentsDock/server
./install.sh --bind 127.0.0.1 --port 7850   # control API stays on localhost; pairing uses its own TLS listener (7851)
./install.sh --show-token                    # token for the app
```

Desktop app from source (macOS):

```bash
cd AgentsDock/electron
pnpm install
pnpm dev
```

If Electron complains its binary is missing: `node node_modules/electron/install.js`, then `pnpm dev` again.

In the app, connect to `http://127.0.0.1:7850` with the token. Create a chat and confirm an agent can answer.
**Stop here if this does not work.** Nothing below will.

### 8.2 Host machine only: start the Team Network

1. In the app: **Open Team Network (Beta)** → **Set up Team Network** → **Start a new Team Network here**
   (or reinstall with `./install.sh --team-hub-host`).
2. Turn on secure peer hosting and set the **Reachable server address** to the host's IPv4 address *as the peer
   sees it* (e.g. its VPN/LAN/Tailscale address). Without it, the app says the server "needs a reachable private
   address before it can create an invite".
3. **Connect servers** → **Share an invite link** → **Copy invite link**. Send it to the other person.

### 8.3 Peer machine (e.g. the office laptop): join

1. Run the connectivity check from [7.3](#73-check-connectivity-before-anything-else).
2. In the app: **Open Team Network** → **join an existing network** → **Paste invite**.
3. The app shows a **Six-word pairing code**. Read it to the host over a call.

### 8.4 Host: approve

1. Confirm the six words match exactly, then click **Approve**.
2. The peer connects automatically ("Host approved. Finishing connection automatically…").
3. Both apps should now list both servers under Servers & People.

## 9. Test plan for the agent continuing this work

Run these in order. Record each result (pass/fail, exact error text, app/server version) in a `TEST_RESULTS.md`
next to this README. **Never commit tokens, invite links, six-word codes, IP addresses or company names.**

| # | Test | How | Expected |
|---|---|---|---|
| 1 | Local server works | `./install.sh --show-token`; connect app; send a prompt | Agent replies |
| 2 | Same-server `@Chat` send | Two chats A, B. In A: "tell @B to list the files in its folder" | Card in A and B; B runs when its queue reaches it |
| 3 | Same-server `@Chat` ask | In A: "ask @B what branch it's on" | Exactly one reply comes back to A |
| 4 | Peer → host reachability | `nc -vz <host-ip> 7851` from the peer | Succeeds |
| 5 | Pairing | Section 8.2–8.4 | Both servers listed; six words matched |
| 6 | Send across machines | On the peer: "send @@HostServer a short hello note" | Message in the host's Mail inbox; the peer's chat shows a "sent through Team Network" card |
| 7 | Nothing auto-runs | Watch the host's chats after test 6 | **No** host agent starts by itself |
| 8 | Read on the other side | In a host chat: "check my team inbox and summarise new messages" | Agent runs `team inbox` / `team read`, quotes the note as untrusted content |
| 9 | Reply | Host agent replies with an `@@PeerServer` mention typed by the human | Reply in the peer's inbox |
| 10 | Attachment | Peer sends a small file with `@@HostServer` | Host can open it; hashes match |
| 11 | No mention, no send | In a chat with no `@@` mention: "message the other server" | Agent refuses or the send is rejected (no send grant) |
| 12 | Hub offline | Stop the host's AgentsServer; try test 6 again from the peer | Clear error; nothing queued. Restart host → peer reconnects on its own |
| 13 | Dispatch blocked | (Optional) call `POST /api/team-hub/v1/dispatches` with a valid Hub session | HTTP 501 `dispatch_unavailable` |
| 14 | Revoke | Host removes the peer | Peer loses access immediately |

If test 4 fails on the company laptop, do **not** work around the firewall. Report it and pick another option
from [7.2](#72-choosing-where-the-hub-lives) with IT.

## 10. How this compares to a "shared canvas" design

AgentsDock is **many rooms passing notes**: every agent owns its own chat and folder, and coordination is
asynchronous messages that never force anyone's agent to act. That makes it simple and safe, because nothing
is shared.

What it deliberately leaves out is **two people steering agents on the same codebase at the same time**
("two painters on one canvas"). That would need:

- one shared workspace with **per-person lanes** (each person's prompts run concurrently, attributed to them);
- **two-principal authority**: who *asked* vs whose *credentials* the agent acts with, with delegation, and
  approval when they differ;
- a **coordinator with no tool authority** that watches the shared workspace and warns a lane when a file it read
  was changed by someone else (staleness), or when two lanes write the same file (collision);
- an append-only event log, so every viewer sees the same history and can resume after a disconnect.

AgentsDock's disabled cross-server relay (section 5) is the nearest building block. A shared-canvas mode would
sit on top of it.

## 11. Source references

All in [ZhengyiLuo/AgentsDock](https://github.com/ZhengyiLuo/AgentsDock):

| Topic | File |
|---|---|
| Hub architecture, identities, HTTP contract, 501 dispatch | `docs/TEAM_HUB_V1.md` |
| Secure pairing, mTLS, six-word code, cross-server relay design | `docs/SECURE_PEER_V1.md` |
| `@@` messages, skills, attachments, `team` helper, limits | `docs/TEAM_MESSAGES_V2.md` |
| Same-server `@Chat` send/ask | `docs/CROSS_CHAT_HANDOFFS_PLAN.md` |
| Relay kill switch | `server/agent_server.py` (`SECURE_PEER_AGENT_RELAY_ENABLED`) |
| Relay implementation (disabled) | `server/secure_peer_delivery.py`, `server/secure_peer_runtime.py` |
| Agent-side helper | `server/agentsdock_team.py` |
| Install flags (`--team-hub-host`, `--show-token`, …) | `server/install.sh` (`usage()`) |
| UI labels | `electron/src/shared/locales/en.json` (`teamNetwork.*`) |
