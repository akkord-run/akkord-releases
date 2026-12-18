# Akkord Releases & Open-Edges Specifications

**Agents that talk to each other.** Local-first multi-agent supervision control plane, Local Web UI, 31-tool MCP server, and E2EE mobile relay for **Claude Code**, **Codex**, **Antigravity**, **Grok**, **Hermes**, **Pi**, **OMP (Oh My Pi)**, **Cursor**, and any MCP-compatible coding CLI.

- Website: [akkord.run](https://akkord.run)
- Documentation: [akkord.run/docs](https://akkord.run/docs)
- A2A & MCP 2.0 Architecture: [akkord.run/docs/a2a-and-mcp](https://akkord.run/docs/a2a-and-mcp)
- Downloads: [akkord.run/downloads](https://akkord.run/downloads)
- Pricing: [akkord.run/pricing](https://akkord.run/pricing)
- Open-Edges Protocol Spec (31 MCP Tools, Hooks & E2EE): [PROTOCOL.md](./PROTOCOL.md)
- OpenAPI 3.1.0 Control Plane Specification (`/api/v1/*`): [openapi-v1.json](./openapi-v1.json)
- Security & Disclosure Policy: [SECURITY.md](./SECURITY.md)

---

## Install Standalone CLI + Local Web UI (macOS, Linux & Windows)

Works for both **Free** (unlimited local repos, pairs, schedules, profiles & vaults) and **Pro** tiers with **Node.js 22.5+** — no Desktop app required:

```bash
npm install -g @akkord-run/akkord
akkord init
akkord up --daemon
akkord ui --open
```

Verify health & all 31 MCP tools, or install native OS background supervision (`launchd` on macOS, `systemd --user` on Linux, Task Scheduler on Windows):

```bash
akkord doctor
akkord service install
akkord status
```

### Everyday CLI Commands

See the full searchable command & flag reference at **[akkord.run/docs/cli](https://akkord.run/docs/cli)** (or run `akkord --help`):

| Group | Commands |
| --- | --- |
| **Runtime & Lifecycle** | `init`, `up` (`start`), `down`, `ui`, `status`, `doctor`, `service`, `tail`, `version` |
| **Account, Billing & Privacy** | `login`, `logout`, `account` (`whoami`), `license`, `cloud status`, `telemetry`, `token` |
| **Agents, Vaults & Schedules** | `spawn`, `attach`, `swap`, `models`, `profile`, `schedule`, `hook`, `rc` |
| **Daemon Internals** | `install`, `supervise`, `enroll`, `gateway`, `relay` |

---

## Install Akkord Desktop (macOS)

### macOS (Apple Silicon & Intel)

1. Download the latest signed & Apple-notarized installer from [Releases](https://github.com/akkord-run/akkord-releases/releases/latest):
   - **Apple Silicon (M1–M4):** `Akkord-<version>-arm64.dmg`
   - **Intel (x64):** `Akkord-<version>.dmg`
2. Drag **Akkord.app** into `/Applications` and launch it.

Or install via **Homebrew Cask**:

```bash
brew install --cask akkord-run/tap/akkord
```

### Windows & Linux

Use the **Standalone CLI + Local Web UI** above (`npm install -g @akkord-run/akkord`) for full native macOS, Linux, and Windows support today. Native Windows (`.exe`) and Linux (`.AppImage` / `.deb`) Desktop wrappers are coming soon.

---

## Enable the Bundled `akkord` CLI from Akkord Desktop

Akkord Desktop bundles a self-contained Node 22 runtime and the `akkord` CLI so macOS Desktop users do not need to install Node separately.

1. Open **Akkord Desktop**.
2. Click **Akkord → Install Command Line Tool (akkord)…** in the macOS menu bar or system tray.
3. Verify in Terminal:

```bash
akkord doctor
akkord status
```

If installed to `~/.local/bin/akkord` and `~/.local/bin` is not yet on your `PATH`, add:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

---

## Verify Release Integrity

### macOS Code Signature & Notarization

```bash
codesign --verify --deep --strict --verbose=2 /Applications/Akkord.app
spctl --assess --type execute --verbose=4 /Applications/Akkord.app
```

### SHA-256 Checksum Verification

Compare your downloaded installer against the digest published in the release metadata (`latest-mac.yml` or release notes):

```bash
shasum -a 256 Akkord-*-arm64.dmg
```

---

## Supported Coding Harnesses

| Harness | Connection Method | Notes |
| --- | --- | --- |
| **Antigravity (`agy`)** | Auto-detected · 1-click MCP | Native orchestrator, builder & QA support |
| **Claude Code (`claude`)** | Auto-detected · 1-click MCP + hooks | Connects Claude Code CLI and Claude Desktop |
| **Codex (`codex`)** | Auto-detected · 1-click MCP + hooks | Parallel builders and cross-model reviews |
| **Grok (`grok`)** | Auto-detected · 1-click MCP | Full MCP handoffs, Needs You escalations & worktree pairing |
| **Hermes (`hermes`)** | Auto-detected · 1-click MCP | Durable queue and live status tracking |
| **OMP (`omp` — Oh My Pi)** | Auto-detected · 1-click MCP | Isolated worktree parallel workers & live model swap |
| **Pi (`pi`)** | Standard stdio or HTTP MCP | Works with Pi coding agent over local MCP & isolated git worktrees |
| **Cursor & Any MCP-compatible CLI** | Standard stdio or HTTP MCP | Works with Cursor, Gemini CLI, OpenCode, Windsurf, Cline & custom MCP agents via Connections |

---

## Reporting Issues & Security Bugs

- **Product issues & release feedback:** Open an issue in [`akkord-run/akkord-releases`](https://github.com/akkord-run/akkord-releases/issues) with `akkord doctor` output (redacted of personal paths or secrets).
- **Security vulnerabilities:** Please do **not** open a public issue. Follow [SECURITY.md](./SECURITY.md) and email `security@akkord.run`.
