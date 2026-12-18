# PUQ-NAS Apps Catalog & SDK (`puq-nas-apps`)

Official application catalog, JSON schemas, reference examples, and AI-ready developer SDK for **PUQ-NAS** (`GNU GPL v3.0`).

---

## App Center Repository URLs

- **Official Stable Catalog (default in PUQ-NAS):**
  `https://raw.githubusercontent.com/puqcloud/puq-nas-apps/main/catalog.json`
- **Dev & Example Catalog (add in `App Center -> Settings -> Package Sources`):**
  `https://raw.githubusercontent.com/puqcloud/puq-nas-apps/main/catalog-dev.json`

---

## For AI Coding Agents

This repository is structured for zero-ambiguity ingestion by AI coding agents:

1. [`ai/llms.txt`](./ai/llms.txt) — Compact machine-readable entry point & non-negotiable rules
2. [`ai/AI-APP-BUILDER-GUIDE.md`](./ai/AI-APP-BUILDER-GUIDE.md) — Step-by-step developer guide (execution modes, `/run/puq/app.sock`, `host.sock`, `X-PUQ-*` headers, `Dockerfile`, `compose.json`)
3. [`ai/PROMPT-TEMPLATE.md`](./ai/PROMPT-TEMPLATE.md) — Ready-to-copy prompt for building a new `.puqapp`
4. [`ai/CHECKLIST.md`](./ai/CHECKLIST.md) — Pre-flight pass/fail verification checklist
5. [`ai/templates/`](./ai/templates/) — Starter `puq-app.json` and `compose.json` for `shared-service`, `shared-personal`, and `per-user-instance`

---

## Reference Example Applications

| Application | Execution Mode | Key Features | Source |
| :--- | :--- | :--- | :--- |
| **Example: Hello PUQ App** | `shared-personal` | UDS IPC (`app.sock`/`host.sock`), multi-window RBAC, tray, widget, Task Scheduler | [`puq-nas-app-example-hello`](https://github.com/puqcloud/puq-nas-app-example-hello) |
| **Example: Stack Notes** | `shared-service` | 3-container Compose stack (`web` + `db` + `worker`) from 1 image, internal bridge isolation | [`puq-nas-app-example-notes-stack`](https://github.com/puqcloud/puq-nas-app-example-notes-stack) |
| **Example: Cloud Workspace** | `per-user-instance` | Isolated per-user container & Btrfs slot, Auto-Sleep, Admin Fleet Manager | [`puq-nas-app-example-cloud-workspace`](https://github.com/puqcloud/puq-nas-app-example-cloud-workspace) |
| **Example: Port Probe** | `shared-service` | Configurable host TCP port (`18090 -> 8090/tcp`), live `port.changed` events, Log Center stdout | [`puq-nas-app-example-port-probe`](https://github.com/puqcloud/puq-nas-app-example-port-probe) |

---

## Repository Structure

```text
puq-nas-apps/
├── catalog.json                    # Official stable application index
├── catalog-dev.json                # Development & example application index
├── icons/                          # SVG icons referenced by catalog entries
├── sdk/
│   ├── PUQ-APP-DEVELOPER-GUIDE.md  # Full AppSDK v1 specification
│   └── schema/
│       ├── puq-app.schema.json     # Draft 2020-12 JSON Schema for puq-app.json
│       └── catalog.schema.json     # Draft 2020-12 JSON Schema for catalog.json
└── ai/                             # AI agent guides, prompts, checklists, and templates
```

## License

Licensed under the [GNU General Public License v3.0](./LICENSE).
