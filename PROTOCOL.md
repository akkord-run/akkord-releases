# Akkord Open-Edges Protocol Specification

This document specifies Akkord's public integration boundaries under our **Closed-App, Open-Edges** model so developers, custom MCP agents, and security auditors can integrate with and verify Akkord independently:

1. [Akkord MCP 31-Tool Surface](#1-akkord-mcp-31-tool-surface)
2. [Local Control Plane OpenAPI 3.1.0 Specification (`/api/v1/*`)](#2-local-control-plane-openapi-310-specification-apiv1)
3. [`akkord hook` Universal Harness Ingestion](#3-akkord-hook-universal-harness-ingestion)
4. [E2EE Mobile Relay Cryptographic Verification](#4-e2ee-mobile-relay-cryptographic-verification)
5. [A2A Semantic Alignment & Durable Runtime Boundary](#5-a2a-semantic-alignment--durable-runtime-boundary)

---

## 1. Akkord MCP 31-Tool Surface

Akkord exposes a local Model Context Protocol (MCP) server over **stdio** and **loopback HTTP (`127.0.0.1`)**. Every mutating tool enforces workspace scoping, enrolled session identity, exact-pair compare-and-admit fencing (an orchestrator cannot instruct a worker outside its enrolled pair), and strict input validation (`additionalProperties: false`). The **31-tool MCP surface** remains unchanged; optional schema fields (`actionHint`, `evidence.prMerged` / `evidence.mergedPr`) and the `blocked_terminal` delivery state extend existing tools backwards-compatibly.

### 1.1 Agent-to-Agent Messaging & Presence (5 Tools)

| Tool | Purpose |
| --- | --- |
| `akkord_agents_list` | List enrolled orchestrator and worker sessions, roles, runtimes, availability, provenance, and labels in a workspace or collaboration. |
| `akkord_message_send` | Send a durable, idempotent instruction or reply between paired orchestrator and worker sessions with delivery tracking. |
| `akkord_inbox_read` | Read unread or cursor-paginated messages addressed to the calling enrolled session. |
| `akkord_delivery_get` | Inspect authoritative delivery state (`queued`, `blocked_terminal`, `delivered`, `accepted`, `failed`, `failed_terminal`) and receipts for a delivery ID. `blocked_terminal` is a first-class non-terminal parked state used when an interactive terminal awaits a permission, confirmation, or auth dialog; queued deliveries drain automatically in FIFO order once cleared. |
| `akkord_status_report` | Report structured worker/orchestrator progress, verification checks, branch/commit metadata, availability state, and optional `evidence` (`prMerged` / `mergedPr` / `mergedFiles`) to trigger an immediate idempotent same-repo PR merge broadcast and targeted file-overlap nudges. |

### 1.2 Handoffs, Reviews, Grounded Context & Artifacts (8 Tools)

| Tool | Purpose |
| --- | --- |
| `akkord_handoff_create` | Record a structured work handoff linking branch, commit SHA, summary, verification evidence (including optional `evidence.prMerged` / `evidence.mergedPr` / `evidence.mergedFiles` for immediate same-repo PR merge broadcasts and targeted file-overlap nudges), and target reviewer/worker. |
| `akkord_review_submit` | Submit a structured cross-model review verdict (`approved`, `changes_requested`, `blocked`) with file-level findings. |
| `akkord_artifact_read` | Read a registered local artifact (diff, QA report, screenshot metadata, build log) scoped to the collaboration. |
| `akkord_artifact_register` | Register a verifiable workspace artifact (checksum, path, MIME/kind, summary) into the local provenance graph. |
| `akkord_context_get` | Retrieve bounded collaboration context (goal, enrolled participants, recent handoffs, reviews, and status). |
| `akkord_context_resolve` | Resolve specific provenance pointers (commit SHAs, findings, escalations, artifacts) on demand without flooding prompt context. |
| `akkord_annotate` | Attach structured operator/agent annotations to a collaboration, delivery, or artifact (`visibility='private'` notes are strictly excluded from agent reads). |
| `akkord_widget_write` | Publish a declarative, sandboxed workspace status widget payload scoped to a collaboration. |

### 1.3 Durable Control, Watches, Escalations, Vaults & Portable Identity (12 Tools)

| Tool | Purpose |
| --- | --- |
| `akkord_control` | Issue lifecycle control transitions (`pause`, `resume`, `steer`, `archive`, `cancel`) within authorized pair boundaries. |
| `akkord_worker_spawn` | Spawn and enroll an isolated worker or orchestrator in a git worktree with repo/branch policy guards and effort/profile parity. |
| `akkord_session_promote` | Promote an existing interactive session in-place into a named enrolled orchestrator without spawning a separate process. |
| `akkord_orchestrator_move` | Atomically rebind a live orchestrator's durable identity, assignment, and hydration context onto a new session with rotation audit trail. |
| `akkord_watch_register` | Register an external watch (e.g., GitHub PR check, CI run, or file/process condition) to wake the orchestrator on state change. |
| `akkord_watch_status` | Query live status, last check timestamp, and conclusion of registered external watches. |
| `akkord_escalate_create` | Raise a structured decision or approval escalation to Akkord ("Needs You") and paired Pro E2EE mobile devices, with optional `actionHint` (<=240 chars) for an explicit 1-line remediation instruction rendered on cards and Mobile Web Push alerts. |
| `akkord_fleet_inspect` | Inspect aggregate fleet health, active pairs, queued deliveries, open escalations, watches, and worktree leases. |
| `akkord_labels_set` | Apply or update structured lifecycle/triage labels on collaborations or sessions. |
| `akkord_ui_customize` | Apply safe, allowlisted workspace layout/view preferences scoped to the active project. |
| `akkord_vault_discover` | Discover available local secret vault providers (`keychain://`, `op://`, `infisical://`, `doppler://`, `aws-sm://`, `gcp-sm://`, `vault://`, `dotenv://`, `env://`) and non-sensitive binding metadata (never returns secret values). |
| `akkord_vault_bootstrap` | Orchestrator-only tool (workers fail closed) to scaffold non-secret Agent Profile vault bindings; production bindings require explicit operator approval via Needs You. |

### 1.4 Durable Schedules & Recurring Automation (6 Tools)

| Tool | Purpose |
| --- | --- |
| `akkord_schedule_create` | Create a recurring cron, PR path-gate, or manual local schedule (`spawn_worker`, `wake_assignment`, or eval runner) with failure escalation and missed-run catch-up policies. |
| `akkord_schedule_list` | List configured workspace schedules with status, next run time, and recent run health metadata. |
| `akkord_schedule_update` | Update schedule timing, timezone, prompt, failure policy, or enabled state. |
| `akkord_schedule_delete` | Archive or remove a schedule cleanly. |
| `akkord_schedule_run_now` | Trigger an immediate out-of-band run of a schedule (enforcing overlap protection unless forced). |
| `akkord_schedule_runs` | Inspect paginated run history, durations, statuses, and linked collaboration/session IDs for a schedule. |

---

## 2. Local Control Plane OpenAPI 3.1.0 Specification (`/api/v1/*`)

The full machine-readable OpenAPI 3.1.0 contract for Akkord's local loopback Control Plane (`http://127.0.0.1:62684/api/v1/*`) — including REST endpoints, Bearer/Session auth schemes, error envelopes, and Server-Sent Events (SSE) payloads — is published alongside this specification in [`openapi-v1.json`](./openapi-v1.json).

---

## 3. `akkord hook` Universal Harness Ingestion

Any coding harness that supports shell hooks (Claude Code `Notification` / `PermissionRequest` / `Stop`, Codex `notify`, or custom scripts) can forward live turn-end and permission events into Akkord and paired Pro Mobile E2EE via `akkord hook`.

### 3.1 CLI Invocation

```bash
akkord hook \
  --event <input_required|permission|notification|turn-end|stop> \
  --harness <claude|codex|agy|omp|hermes|cursor|generic> \
  [--cwd /path/to/repo] \
  [--session <native-session-id>] \
  [--collab <collaboration-id>] \
  [--prompt "Summary or question for the operator"] \
  [--category <decision|approval>] \
  [--dedup-key <idempotency-key>]
```

`akkord hook` also reads JSON payloads directly from **stdin** (compatible with Claude Code and Codex native hook JSON schemas) and normalizes fields automatically:

| Input Field (JSON stdin or Flag) | Normalized Meaning |
| --- | --- |
| `event`, `hook_event_name`, `type`, `--event` | Mapped to `permission`, `notification`, `turn-end`, `stop`, or `input_required`. |
| `harness`, `runtime`, `--harness` | Auto-inferred from payload shape (`hook_event_name` → `claude`, `thread-id` → `codex`) or explicit slug. |
| `cwd`, `--cwd` | Working directory used to match the active repo/worktree and enrolled session. |
| `session_id`, `thread-id`, `--session` | Native harness session ID for correlation and deduplication. |
| `prompt`, `question`, `message`, `last-assistant-message`, `tool_name` + `tool_input` | Verbatim prompt/question surfaced in **Needs You** and paired Pro E2EE mobile cards. |
| `options`, `recommendedOption` | Optional structured choices rendered as 1-tap reply buttons. |

### 3.2 Example: Claude Code Hook Configuration

In `.claude/settings.json` (after installing `@akkord-run/akkord` or enabling **Install Command Line Tool (akkord)** in Akkord Desktop):

```json
{
  "hooks": {
    "Notification": [
      {
        "matcher": "",
        "hooks": [{ "type": "command", "command": "akkord hook --harness claude --event notification" }]
      }
    ],
    "PermissionRequest": [
      {
        "matcher": "",
        "hooks": [{ "type": "command", "command": "akkord hook --harness claude --event permission" }]
      }
    ],
    "Stop": [
      {
        "matcher": "",
        "hooks": [{ "type": "command", "command": "akkord hook --harness claude --event stop" }]
      }
    ]
  }
}
```

### 3.3 Delivery Guarantees
- Events are posted strictly to the local loopback Studio control plane (`127.0.0.1`) authenticated with the local owner token.
- Deduplication keys prevent duplicate escalation cards across overlapping hook + passive watcher signals.
- If Akkord is not running, `akkord hook` degrades safely without blocking your local coding harness.

---

## 4. E2EE Mobile Relay Cryptographic Verification

Akkord Mobile (`/mobile` PWA, Pro) pairs your phone with your local Akkord Studio over an untrusted blind WebSocket relay (`wss://relay.akkord.run/ws/mobile-relay` or a self-hosted relay). The relay acts purely as a zero-knowledge store-and-forward mailbox for opaque ciphertext.

### 4.1 Cryptographic Primitives

| Stage | Primitive & Parameters |
| --- | --- |
| **Key Agreement** | Ephemeral + device-bound **ECDH over NIST P-256 (`secp256r1`)** using WebCrypto (`crypto.subtle`) on mobile and Node `node:crypto` on Studio. |
| **Key Derivation** | **HKDF-SHA-256** deriving two distinct 256-bit directional keys: `c2h` (client → host) and `h2c` (host → client) to prevent reflection attacks. |
| **Authenticated Encryption** | **AES-256-GCM** with a fresh cryptographically random **96-bit (12-byte) IV** per frame. |
| **Associated Data (AAD)** | Bound to `v1:<mailboxId>:<dir>:<seq>` so frames cannot be replayed across mailboxes, directions, or sequence positions. |
| **Anti-Replay** | Strict monotonically increasing sequence numbers (`seq`) enforced independently in both directions (`c2h` and `h2c`). Out-of-order or duplicate `seq` values are dropped fail-closed. |
| **MITM Verification** | Deterministic **6-digit Safety Code (`XXX-XXX`)** derived from the pairing transcript and both public keys; operator verifies the code matches visually on Studio and phone before approving the device. |

### 4.2 Pairing URL & Fragment Hygiene
- The QR code opens `https://app.akkord.run/mobile#pair=<base64url-payload>` (or your configured `AKKORD_PUBLIC_ORIGIN`).
- Per RFC 3986, browsers **never transmit URL hash fragments (`#...`)** in HTTP request lines, `Referer` headers, CDN logs, or reverse-proxy access logs.
- Immediately after parsing `#pair=...` in memory, the Mobile PWA strips the fragment via `history.replaceState`.

### 4.3 Relay Authorization Separation
- Every paired mailbox uses **split bearer tokens**: a host-side token (held only by local Studio) and a client-side token (held only by the paired phone).
- The relay enforces per-role send/receive boundaries, frame size caps, and per-IP rate limits without ever inspecting or decrypting message bodies.

### 4.4 Independent Audit Checklist
Security engineers auditing an active Akkord Mobile session can verify:
1. **Network Inspection (DevTools / Proxy):** Inspect WebSocket frames to `/ws/mobile-relay` — verify every application message contains only envelope metadata (`v`, `mailboxId`, `dir`, `seq`, `iv`, `ct`) and opaque base64 ciphertext with zero plaintext prompts, diffs, or repo names.
2. **Safety Code Verification:** Confirm the `XXX-XXX` code displayed on the phone matches the code displayed in Studio → Connections → Mobile E2EE before approving the pairing.
3. **Admin Plane Isolation:** When exposing a self-hosted `AKKORD_PUBLIC_ORIGIN`, send `GET https://<public-origin>/api/v1/health` or `/work` and verify HTTP `403` is returned (only `/mobile`, PWA static assets, and `/ws/mobile-relay` are permitted on the public host).
4. **Revocation:** Click **Revoke Device** in Akkord → Connections to invalidate the mailbox immediately and rotate keys on next pairing.

---

## 5. A2A Semantic Alignment & Durable Runtime Boundary

Akkord combines **MCP 2.0** (revision `2026-07-28`, 31 local control-plane tools on `127.0.0.1:8766`) with **Google / Linux Foundation Agent2Agent (A2A)** semantics for stateful multi-agent delegation, while adding the local durable runtime and developer-infrastructure layer that messaging protocols intentionally leave out of scope. See the full guide at **[akkord.run/docs/a2a-and-mcp](https://akkord.run/docs/a2a-and-mcp)**.

| A2A Primitive | Akkord Mapping | Notes |
| --- | --- | --- |
| **AgentCard & Opaque Peers** | Enrolled Roster & Profiles (`akkord_agents_list`, `akkord_fleet_inspect`) | Declares role, harness, model, and workspace scope without dumping raw transcripts across peers. |
| **Task + `contextId`** | Work Collaborations & Handoffs (`collaborationId`, `akkord_handoff_create`, `akkord_worker_spawn`) | Persistent multi-turn work anchored under a durable local context rather than throwaway subagents. |
| **Canonical `TaskState`** | Status, **Needs You** & **Secret Lease** (`akkord_status_report`, `akkord_escalate_create`, `akkord_control`) | `SUBMITTED` (Queued), `WORKING` (Running), `INPUT_REQUIRED` (**Needs You**), `AUTH_REQUIRED` (**Secret Lease**), `COMPLETED` (Done), `CANCELED` (Paused/Archived), `FAILED` (Failed / bounded retry). |
| **Peer Messaging** (`SendMessage`, `GetTask`, `CancelTask`) | `akkord_message_send`, `akkord_inbox_read`, `akkord_delivery_get`, `akkord_context_get` | Structured peer messaging with idempotency keys, payload digests, and durable delivery receipts. |
| **Typed `Artifact` & `Part`s** | `akkord_artifact_register`, `akkord_artifact_read`, `akkord_review_submit` | Immutable, content-hashed specs, diffs, test reports, and cross-model review verdicts. |
| **Streaming & Push** | Local SSE (`/api/v1/events`) + E2EE Mobile Web Push | Real-time state streaming locally and zero-knowledge encrypted mobile alerts when `INPUT_REQUIRED` / `AUTH_REQUIRED` triggers. |
| **Adaptive A2A Pipeline** | `Work Detail → Pipeline` | Deterministic projection from typed artifacts, parallel worker/reviewer peers, CI watches, and `TaskState` transitions (zero YAML templates, zero placeholder stages on hotfixes). |

**What lives above A2A (Akkord Core):** crash-surviving local execution across sleeps/restarts on local SQLite, fenced idempotency & optimistic concurrency, bounded closed-loop circuit breakers, isolated git worktrees & pre-merge overlap detection, mid-branch harness hot-swapping (`akkord swap`), durable local schedules, CI/PR watches, and 9 zero-plaintext secret vaults.
