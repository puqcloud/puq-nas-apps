# PUQ-NAS Apps Catalog & SDK (`puq-nas-apps`)

Official self-contained application repository, JSON schemas, reference examples, and AI-ready developer SDK for **PUQ-NAS** (`GNU GPL v3.0`).

---

## App Center Repository URLs

All paths inside `index.json` are **relative** to the index URL, making the repository completely portable across GitHub, internal GitLab, or custom HTTPS mirrors.

- **Official Stable Catalog (`main` branch, default in PUQ-NAS):**
  `https://raw.githubusercontent.com/puqcloud/puq-nas-apps/main/index.json`
- **Dev & Example Catalog (`dev` branch, GitHub):**
  `https://raw.githubusercontent.com/puqcloud/puq-nas-apps/dev/index.json`
- **Dev & Example Catalog (`dev` branch, Internal GitLab):**
  `https://git.puq.info/puq-nas/puq-nas-apps/-/raw/dev/index.json`

---

## For AI Coding Agents

This repository is structured for zero-ambiguity ingestion by AI coding agents:

1. [`ai/llms.txt`](./ai/llms.txt) — Compact machine-readable entry point & non-negotiable rules
2. [`ai/AI-APP-BUILDER-GUIDE.md`](./ai/AI-APP-BUILDER-GUIDE.md) — Step-by-step developer guide for building a PUQ-NAS app
3. [`ai/AI-REPO-BUILDER-GUIDE.md`](./ai/AI-REPO-BUILDER-GUIDE.md) — Step-by-step guide for creating & hosting a custom PUQ-NAS App Repository (`index.json`)
4. [`ai/PROMPT-TEMPLATE.md`](./ai/PROMPT-TEMPLATE.md) — Ready-to-copy prompt for building a new `.puqapp`
5. [`ai/CHECKLIST.md`](./ai/CHECKLIST.md) — Pre-flight pass/fail verification checklist
6. [`ai/templates/`](./ai/templates/) — Starter `puq-app.json` and `compose.json` for `shared-service`, `shared-personal`, and `per-user-instance`

---

## Official Applications

| Application | Version | Execution Mode | Key Features | Source |
| :--- | :--- | :--- | :--- | :--- |
| **PUQ Backup Center** | `1.1.0` | `shared-service` | Pull-based Btrfs incremental backups (`delta_v2`, SSH/`rsync`, `SFTP`, `SMB`, `NFS`, `S3`), user `homes`, KVM VMs & Compose projects, granular multi-select Restore Portal, orphan recovery | `puq-nas-app-backup-center` |
| **PUQ Download Manager** | `1.0.0` | `shared-service` | Multi-protocol BitTorrent (`.torrent` & `magnet:`) and HTTP/HTTPS/FTP/SFTP transfers, 7x24 speed schedules, per-user `home/Download` & share routing, auto-extraction, search plugins, desktop tray popover | `puq-nas-app-download-manager` |

---

## Reference Example Applications (`dev` branch)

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
├── index.json                      # Self-contained repository index (inline manifest, compose, locales + relative icon paths)
├── apps/<app_id>/                  # Per-app package metadata (puq-app.json, compose.json, locales/, assets/)
├── sdk/
│   ├── PUQ-APP-DEVELOPER-GUIDE.md  # Full AppSDK v1 specification
│   └── schema/
│       ├── puq-app.schema.json     # Draft 2020-12 JSON Schema for puq-app.json
│       └── index.schema.json       # Draft 2020-12 JSON Schema for index.json
└── ai/                             # AI agent guides, prompts, checklists, and templates
```

> **Offline Installation (`Manual Install`):** `.puqapp` archives (`tar.gz` of `apps/<app_id>/`) are supported for offline installation and local testing.

## License

Licensed under the [GNU General Public License v3.0](./LICENSE).
