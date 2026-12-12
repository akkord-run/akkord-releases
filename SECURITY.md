# Security Policy

Akkord is engineered **local-first** under a **Closed-App, Open-Edges** security model: your source repositories, git worktrees, and secret values stay on your local machine, while all external edges (31-tool MCP contract, `/api/v1/*` OpenAPI 3.1.0 spec, `akkord hook` ingestion, `akkord://` deep links, and E2EE Mobile Relay cryptography) are documented for independent verification in [PROTOCOL.md](./PROTOCOL.md) and [openapi-v1.json](./openapi-v1.json).

---

## Reporting a Vulnerability

Please **do not** report security vulnerabilities through public GitHub issues or discussions.

Instead, send a report directly to:

- **Email:** `security@akkord.run`
- **Subject:** `[SECURITY] <short summary>`

Please include:
1. Affected component and version (e.g., `@akkord-run/akkord` CLI `v1.0.0`, Akkord Desktop `v1.0.0`, Mobile PWA, or Managed Blind Relay).
2. Clear reproduction steps or a minimal proof-of-concept.
3. Potential impact and any suggested remediation.

### Response Commitments
- **Acknowledgement:** Within 48 hours of receipt.
- **Triage & Severity Assessment:** Within 5 business days.
- **Coordinated Disclosure:** We work with researchers on a mutually agreed disclosure timeline once a signed fix is available.

### Safe Harbor
We will not pursue legal action against researchers who conduct good-faith security testing within scope, avoid accessing or modifying other users' data, avoid service disruption (DoS), and report findings promptly to `security@akkord.run`.

---

## Security Architecture & Invariants

### 1. Local-First Control Plane & OAuth 2.1 PKCE
- Local Studio UI and the local MCP HTTP bus bind strictly to **loopback (`127.0.0.1`)**.
- Free local execution works 100% locally with zero mandatory cloud egress.
- Optional cloud sign-in (for Pro remote access, Mobile E2EE relay, and multi-device sync on `app.akkord.run`) uses **OAuth 2.1 with PKCE (`S256`)**, minimal GitHub scopes (`read:user user:email`), one-shot session-bound verifiers, and immediate callback parameter stripping via `history.replaceState`.
- Even when an external reverse proxy (`AKKORD_PUBLIC_ORIGIN`) is configured for Mobile E2EE, Studio admin routes (`/work`, `/auth`, `/api/v1/*`) return `403` on non-loopback hosts; only the E2EE `/mobile` shell and `/ws/mobile-relay` endpoint are exposed.

### 2. Electron Desktop Hardening
Packaged Akkord Desktop releases enforce:
- `contextIsolation: true`, `sandbox: true`, `nodeIntegration: false`, `nodeIntegrationInSubFrames: false`, `webviewTag: false`.
- **Electron Fuses** locked before code signing and Apple notarization:
  - `RunAsNode: false`
  - `EnableCookieEncryption: true`
  - `EnableNodeOptionsEnvironmentVariable: false`
  - `EnableNodeCliInspectArguments: false`
  - `EnableEmbeddedAsarIntegrityValidation: true`
  - `OnlyLoadAppFromAsar: true`
- **Strict navigation & IPC guards:** All renderer IPC calls verify `event.senderFrame === mainWindow.webContents.mainFrame` on the active loopback origin.
- **Fail-closed `akkord://` deep links:** Only allowlisted actions (`activate`, `auth/callback`, `open/<safe-route>`) are accepted; disallowed schemes (`javascript:`, `file:`, `data:`), path traversal, credentials, and unknown hosts are rejected before reaching the renderer.
- **Safe CLI installation:** `Install Command Line Tool (akkord)` writes an atomic, marked wrapper script to user-writable `~/.local/bin/akkord` (or writable `/usr/local/bin/akkord`) without invoking `sudo` or clobbering unrelated binaries.

### 3. Zero-Plaintext Multi-Vault Agent Profiles
- Staging tokens and API credentials stay inside your chosen local vault (`keychain://`, `op://`, `infisical://`, `doppler://`, `aws-sm://`, `gcp-sm://`, `vault://`, `dotenv://`, `env://`).
- Secrets are injected strictly into scoped child process environments at runtime and scrubbed from logs, error messages, and UI provenance views.
- Operator notes marked `visibility='private'` are strictly excluded from all MCP agent reads and FTS5 searches.

### 4. End-to-End Encrypted Mobile Relay (Pro)
- Every phone-to-Studio session establishes `ECDH P-256` + `HKDF-SHA-256` directional keys (`c2h` / `h2c`) and `AES-256-GCM` encryption with 96-bit random IVs, AAD binding, monotonic sequence anti-replay, and a visual 6-digit Safety Code (`XXX-XXX`).
- The pairing secret travels strictly inside the URL hash fragment (`#pair=...`) and is never transmitted in HTTP requests or server logs.
- The blind relay forwards opaque ciphertext frames only and never holds session decryption keys. See [PROTOCOL.md](./PROTOCOL.md#4-e2ee-mobile-relay-cryptographic-verification) for full verification details.

### 5. Optional Cloud Semantic Needs You Judge (Pro, BYOK) — Data Boundary & Opt-Out
- On Free, turn classification is 100% local and deterministic (zero cloud egress).
- On Pro, `/v1/classify-turn` is strictly **BYOK** by default: when you configure your own API key (Gemini, OpenAI, Anthropic, OpenRouter, or compatible), the key travels via `X-Akkord-Byok-Key`, is held strictly in request-scoped memory, and is never logged or persisted. If no BYOK key is configured, Akkord stays 100% local deterministic with zero cloud LLM calls.
- **Strict minimal payload:** Only the final assistant turn snippet (double-redacted on client and server, capped at 3,200 characters, 16 KB total body limit) is sent — **never** source files, git diffs, terminal buffers, or credentials. Usage metering records counts/latency/tokens only and never stores prompt or transcript text.
- **Enterprise:** Custom contractual Zero-Data-Retention (ZDR) inference routing (AWS Bedrock, Fireworks ZDR, Google Vertex, or private VPC) is available on Enterprise plans.

### 6. Zero-Code-Egress Version Checks, Opt-In Telemetry & In-App Feedback
- **Zero code, prompt, repo, or secret egress:** None of Akkord's update check, telemetry, or feedback endpoints ever read or transmit repository names, file paths, source code, git diffs, prompts, or credentials.
- **24-hour zero-PII update check (`GET https://api.akkord.run/v1/version`):** Non-blocking check cached locally for 24 hours in `~/.akkord/update-check.json` (mode `0600`). Sends only coarse `surface`, `os`, `arch`, and current version metadata (zero install ID, zero IP logging, zero PII). Disabled automatically in CI (`CI=true`) and can be disabled anytime via `AKKORD_NO_UPDATE_CHECK=1`.
- **Default-OFF opt-in anonymous telemetry (`POST https://api.akkord.run/v1/telemetry`):** Strictly disabled by default (`anonymousTelemetryOptIn: false`). When explicitly enabled via `akkord telemetry on` or Studio Settings, sends only allowlisted lifecycle events (app start, harness spawn slug, sanitized error class name, onboarding/pair milestones) through our first-party allowlist proxy with a random local `inst_<uuid>` and person profiles disabled. Unknown properties are stripped server-side, and `AKKORD_TELEMETRY=0` hard-disables emission even if opted in.
- **User-initiated feedback (`POST https://api.akkord.run/v1/feedback`):** Triggered solely when you submit the in-app **Send Feedback** modal. Payloads are strictly schema-validated, scrubbed with server-side secret redaction before storage, rate-limited per IP, and carry only your message, optional reply email, app version, OS, surface, and current route (never code, repositories, or diffs).

---

## Supported Versions

| Version | Security Updates |
| --- | --- |
| `1.0.x` (Latest) | Supported |
| `< 1.0.0` | Unsupported (upgrade via auto-updater, npm, or GitHub Releases) |
