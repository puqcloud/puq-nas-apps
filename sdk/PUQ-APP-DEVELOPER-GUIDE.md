# PUQ-NAS Application Developer Guide (`PUQ AppSDK` v1)

This guide defines the complete, authoritative specification for building native **PUQ-NAS** applications (`.puqapp`). Any AI coding agent or developer following this document can build, test, and package a fully compliant PUQ-NAS application.

---

## 1. Archive Structure (`.puqapp`)

A `.puqapp` package is a gzipped tar archive (`<app_id>-<version>.puqapp`) with the following layout:

```text
<app_id>-<version>.puqapp
├── puq-app.json            # Required: canonical manifest (validated against puq-app.schema.json)
├── compose.json            # Required: canonical JSON Docker Compose definition
├── locales/
│   ├── en.json             # Required: default English translations for manifest/UI/tasks
│   └── <lang>.json         # Optional: additional language files (e.g. de.json, uk.json)
├── assets/
│   ├── icon.svg            # Required: square app icon
│   └── tray/               # Optional: state-specific tray SVG icons
├── LICENSE.txt             # Optional (required if proprietary: true)
└── README.md               # Optional: package documentation
```

> [!IMPORTANT]
> **Canonical JSON Only:** `puq-app.json` and `compose.json` MUST be valid JSON. Do not use YAML (`puq-app.yaml` / `compose.yaml`). Pre-built Docker image tarballs must NOT be embedded in `.puqapp`; `compose.json` references registry images and tags/digests.

---

## 2. `Dockerfile` and `compose.json` Rules

### 2.1. Required OCI Labels
Add OCI labels in `Dockerfile` (and mirror `io.puqnas.app.*` in `compose.json`):

```dockerfile
LABEL io.puqnas.app.id="hello-puq-app" \
      io.puqnas.app.role="primary" \
      org.opencontainers.image.title="Hello PUQ App" \
      org.opencontainers.image.licenses="GPL-3.0-or-later"
```

### 2.2. `primary_service` and Multi-Container Stacks
- Every app declares `primary_service` in `puq-app.json` (e.g., `"app"`).
- `primary_service` MUST listen for HTTP/1.1 + WebSocket/SSE on Unix Domain Socket **`/run/puq/app.sock`** (permissions `0660` or `0666` inside `/run/puq/`).
- Auxiliary services (`db`, `redis`, `worker`) run on the isolated internal network `puqapp-<app_id>` (`internal: true` where possible), NEVER receive `/run/puq/*` sockets, and NEVER publish host ports directly.
- Handle `SIGTERM` gracefully (10s shutdown window) so `Auto-Sleep`, restarts, and volume migrations never corrupt data.
- Never hardcode host filesystem paths (`/mnt/...`), host ports, or NAS passwords. Always read configuration from environment variables and `/run/puq/context.json`.

---

## 3. Execution Modes & Folder Isolation (`puq-app.json`)

| `execution_mode` | Runtime Topology | Folder & User Isolation |
| :--- | :--- | :--- |
| **`shared-service`** | Single shared stack (`puqapp-<id>`). | Admin assigns Shared Folders during install (`folder_access.shared_folders` -> `/puq/shares/<id>`). Users with `Application Privileges` for this app access those folders *only through the app's logic*, even without direct SMB/File Manager access. |
| **`shared-personal`** | Single shared stack serving all authorized users. | Gateway passes verified `X-PUQ-User`, `X-PUQ-UID`, `X-PUQ-GID`, `X-PUQ-Groups`. App stores per-user state under `/puq/app-data/users/<uid>/` and queries user-permitted mounts via `host.sock`. |
| **`per-user-instance`** | Dedicated isolated stack `puqapp-<id>-u<uid>` per user, launched on demand. | `puqnas-apps` bind-mounts **only** that user's `@homes/<user>` -> `/puq/home` (`rw`) and their permitted `@shares/<Name>` -> `/puq/shares/<Name>` (`rw` or `ro,bind`). Supports `Auto-Sleep` (`instance_policy.default_idle_sleep_minutes`) and Admin instance controls (`Stop` / `Restart` / `Stop All`). |

---

## 4. Storage Slots (`storage_slots`)

Applications declare named storage slots with a tier hint so administrators can place databases on SSD/NVMe and bulk media on HDDs, and later migrate individual slots between volumes:

```json
"storage_slots": [
  {
    "id": "database",
    "label": "Application Database",
    "description": "Metadata and SQLite/PostgreSQL storage (SSD recommended).",
    "container_path": "/puq/slots/database",
    "tier_hint": "flash",
    "required": true
  },
  {
    "id": "library",
    "label": "Media Library",
    "description": "Large media files and thumbnails.",
    "container_path": "/puq/slots/library",
    "tier_hint": "any",
    "required": true
  }
]
```

---

## 5. Windows, URL Routing & Auth (`windows`)

Apps can declare multiple UI windows (e.g. a client window and an admin-only settings window):

```json
"windows": [
  {
    "id": "main",
    "title": "Hello PUQ App",
    "path": "/",
    "role": "user",
    "main_menu": true,
    "open_mode": "both",
    "default_open_mode": "window",
    "default_width": 980,
    "default_height": 680
  },
  {
    "id": "admin",
    "title": "Hello PUQ Admin",
    "path": "/admin/",
    "role": "admin",
    "main_menu": true,
    "open_mode": "both",
    "default_open_mode": "window",
    "default_width": 900,
    "default_height": 640
  }
]
```

- **Main Menu & 3 Distinct Author Icons (`icon`, `windows[].icon`, `main_menu`):**
  - **App Center Store Icon:** Top-level `"icon": "assets/icon.svg"` (shown in App Center cards & detail view).
  - **User Application Icon:** `"icon": "assets/app-icon.svg"` inside the `role: "user"` window entry (shown in Main Menu, Desktop Shortcuts, and Taskbar).
  - **Admin Console Icon:** `"icon": "assets/admin-icon.svg"` inside the `role: "admin"` window entry (shown in Main Menu, Desktop Shortcuts, and Taskbar for administrators).
  - If a window omits `"icon"`, it automatically falls back to the top-level package `"icon"`. Any window with `"main_menu": true` (default) appears in the PUQ-NAS **Main Menu** for permitted users.
  - Icons may be `.svg` or `.png` (max 256 KiB). SVGs are served safely via `/api/v1/apps/<id>/icon?window=<win_id>` with a strict `Content-Security-Policy` and **must not** contain `<script>`, `javascript:`, `<foreignObject>`, or inline `on*=` attributes (rejected at package validation time).
- **Launch Mode (`open_mode` & `default_open_mode`):**
  - `"open_mode": "window"` — always opens inside an isolated Web Desktop `iframe` window.
  - `"open_mode": "new_tab"` — always opens `/app/<app_id><path>` in a new browser tab (recommended for full-screen apps or apps setting custom `X-Frame-Options`).
  - `"open_mode": "both"` *(default)* — supports both modes; `"default_open_mode"` (`"window"` or `"new_tab"`, default `"window"`) sets the initial behavior, while administrators (in App Center) and users (in Main Menu / Desktop context menu) can customize their preferred launch mode.
- **Gateway Proxy URL:** `https://<nas>:3035/app/<app_id><path>` (e.g. `/app/hello-puq-app/` and `/app/hello-puq-app/admin/`).
- **Direct URL Auth Redirect:** If an unauthenticated user opens `/app/<app_id>/...` directly, `puqnas-gateway` redirects (`302`) to `/#/login?redirect=/app/<app_id>/...`, performs standard 2-step + 2FA login, verifies `Application Privileges` (plus `administrators` membership for `role: "admin"`), wakes `per-user-instance` if sleeping, and forwards the user to the app.
- **Relative Asset Paths:** Always use relative paths (`./assets/app.js` or `${PUQ_BASE_PATH}/...`), never root-relative `/assets/app.js`, so routing under `/app/<app_id>/` works seamlessly.

---

## 6. Runtime Environment, Default Mounts & Headers

### 6.1. Always-Injected Mounts & Env Vars
Every `PUQ App` container automatically receives:
- `/etc/localtime` (`ro`), `/etc/timezone` (`ro`), and `TZ` env var.
- `/etc/ssl/certs/ca-certificates.crt` (`ro`) including **`PUQ-NAS Local CA`**.
- `/run/puq/context.json` (`ro`, atomically updated on port/locale/hardware changes).
- `/run/puq/i18n/` (`ro`) containing PUQ-NAS system translation dictionaries (`en.json`, etc.).
- **In `primary_service` only:** `/run/puq/host.sock`, `/run/puq/app.sock`, `/run/puq/app.token` (`0400`), and optional `/run/puq/docker.sock` (when `docker_access != "none"`).

Environment variables injected into `primary_service`:
- `PUQ_APP_ID`, `PUQ_APP_VERSION`, `PUQ_INSTANCE_MODE`, `PUQ_BASE_PATH=/app/<app_id>`
- `PUQ_APP_SOCKET=/run/puq/app.sock`, `PUQ_HOST_SOCKET=/run/puq/host.sock`
- `PUQ_APP_TOKEN_FILE=/run/puq/app.token`, `PUQ_CONTEXT_FILE=/run/puq/context.json`
- `PUQ_SLOT_HOST_<SLOT_UPPER>` (e.g. `PUQ_SLOT_HOST_BACKUP_STORAGE=/mnt/volumes/<vol>/@puq-apps/<id>/slots/backup_storage`): host-side path of each storage slot, useful when calling host-side `host.sock` APIs such as Btrfs snapshot operations
- For `per-user-instance`: `PUQ_USER_UID`, `PUQ_USERNAME`

### 6.2. Example `/run/puq/context.json`
```json
{
  "nas": {
    "hostname": "puqnas",
    "version": "1.0.0",
    "default_language": "en",
    "default_theme": "light",
    "date_format": "YYYY-MM-DD",
    "time_format": "24h"
  },
  "app": {
    "id": "hello-puq-app",
    "version": "1.0.0",
    "execution_mode": "shared-personal",
    "base_path": "/app/hello-puq-app"
  },
  "network": {
    "assigned_ports": {
      "stream": { "protocol": "tcp", "host_port": 9443, "container_port": 9443 }
    }
  },
  "storage": {
    "slots": {
      "data": "/puq/slots/data"
    },
    "shares": {}
  },
  "hardware": {
    "gpus": [],
    "display_seat": null,
    "usb_devices": []
  }
}
```

### 6.3. Trusted Proxy Headers (`X-PUQ-*`)
`puqnas-gateway` strips any client-supplied `X-PUQ-*` headers and injects verified headers on every proxied HTTP/WebSocket request:
- `X-PUQ-User`: authenticated username (e.g. `admin`)
- `X-PUQ-UID`: numeric UID (e.g. `1000`)
- `X-PUQ-GID`: numeric primary GID
- `X-PUQ-Groups`: comma-separated groups (e.g. `administrators,users`)
- `X-PUQ-Role`: `admin` or `user`
- `X-PUQ-App-ID`: `<app_id>`
- `X-PUQ-Window-ID`: matched window ID from `puq-app.json` (e.g. `main` or `admin`)
- `X-PUQ-Window-Role`: `user` or `admin` (use this header — with `X-PUQ-Role == "admin"` fallback — to guard admin endpoints so NAS admins can also delegate specific admin endpoints to non-admin users via `User & Group`)
- `X-PUQ-Language`: caller's active language code (e.g. `en`)
- `X-PUQ-Theme`: caller's active UI theme (`light` or `dark`)

> [!NOTE]
> **Per-Endpoint RBAC (`User & Group -> Applications`):** Each `windows[]` entry registers its own permission key `app:<app_id>:<window_id>`. On install, the `users` group receives `Allow` on `role: "user"` endpoints only, and the `administrators` group receives `Allow` on `role: "admin"` endpoints only. Administrators can delegate or deny individual endpoints per user/group.

---

## 7. Bidirectional Unix Socket Contracts

### 7.1. App Endpoints (`app.sock` — called by PUQ-NAS)
| Method & Path | Required | Purpose |
| :--- | :---: | :--- |
| `GET /_puq/v1/health` | Yes | Returns `200 {"status":"ok"}` when ready (used for startup & update rollback). |
| `GET /_puq/v1/activity` | Yes | Returns `200 {"busy":false,"active_sessions":0}` so `Auto-Sleep` never kills active streams/jobs. |
| `GET /_puq/v1/state?uid=<uid>` | Yes | Returns `{"tray":{...},"widget":{...}}` for the requested user. |
| `POST /_puq/v1/tray/action` | If tray | Handles tray menu click `{"uid":1000,"action":"..."}`. |
| `POST /_puq/v1/tasks/{task_id}/run` | If tasks | Executes a `scheduled_tasks` entry triggered by `Task Scheduler`. |
| `POST /_puq/v1/events` | Yes | Receives host events: `port.changed`, `shares.updated`, `locale.changed`, `theme.changed`, `display.switched`, `user.deleted`, `system.pre_shutdown`. |
| `GET /api/tray/status` | If `tray.enabled` | Per-user taskbar tray status (`visible`, `icon_id`, `badge`, `menu_mode`, `menu`, `toast`). |
| `POST /api/tray/action` | If `tray.enabled` | Handles declarative tray menu `action`, `toggle`, and `submenu` clicks (`{"action_id":"...","payload":{...}}`). |

### 7.2. Host Endpoints (`host.sock` — called by App with `Authorization: Bearer <PUQ_APP_TOKEN>`)

> [!IMPORTANT]
> **Always attach `Authorization: Bearer <token>`:** Every request over `/run/puq/host.sock` MUST read the token from `PUQ_APP_TOKEN_FILE` (`/run/puq/app.token`) and send `Authorization: Bearer <token>`. Unauthenticated calls are rejected with `401 {"error":"missing bearer token"}`.

| Method & Path | Required Permission | Purpose |
| :--- | :--- | :--- |
| `POST /internal/app-api/v1/tray/invalidate` | `desktop.tray` | Ask Web Desktop to refresh tray/widget state for a user or all users. |
| `POST /internal/app-api/v1/notifications` | `notifications.send` | Send a notification to Notification Center & configured Email/Webhook rules. |
| `GET /internal/app-api/v1/users/current?uid=<uid>` | `users.read` | Fetch user profile, language, and role. |
| `GET /internal/app-api/v1/users/{uid}/mounts` | `shares.read` | List authorized share paths for `shared-personal` mode. |
| `GET /internal/app-api/v1/storage/status` | `nas.storage.read` | Inspect pool/volume health & free space. |
| `POST /internal/app-api/v1/display/switch` | `hardware.display` | Request seat/output metadata or notify display readiness. |
| `GET /internal/app-api/v1/instances` | `instances.manage` | List per-user app instances & idle state. |
| `POST /internal/app-api/v1/instances/{username}/{start,stop,restart}` | `instances.manage` | Start, stop, or restart a user instance (`DELETE` removes instance). |
| `POST /internal/app-api/v1/instances-restart-all`, `PUT /internal/app-api/v1/instance-policy` | `instances.manage` | Restart all instances or update idle sleep policy. |
| `GET/POST /internal/app-api/v1/tasks`, `PATCH .../tasks/{id}`, `POST .../tasks/{id}/{log,cancel}` | `scheduler.manage` | Report & mirror background jobs into the unified PUQ-NAS Task Monitor (`ZoneApps`). |
| `GET /internal/app-api/v1/schedules`, `PUT/DELETE .../schedules/{name}`, `POST .../schedules/{name}/{run,cancel}` | `scheduler.manage` | Register cron schedules (`overlap_policy`: `skip\|queue\|allow`); triggers invoke `POST /_puq/v1/tasks/{task_id}/run` on `app.sock`. |
| `GET/POST/DELETE /internal/app-api/v1/backup-provider/*` | `backup.provider` | Universal Backup Provider API v1 (`capabilities`, `targets`, `targets/{id}/tree`, `users`, `remote-backups`, `snapshots/{prepare,export-stream,commit-or-release,abort}`, `restore`, `btrfs/{volumes,stats,run/*,snapshot/*,gc,dedup,verify}`). Remote nodes also expose `POST /api/v1/backup-provider/pair` over pinned HTTPS. |

---

## 8. External Ports, Hardware (`PUQ Seat & Hardware Broker`), and `docker.sock`

- **External Ports (`ports`):** Declare `ports` only when direct TCP/UDP access on the NAS IP is required (e.g. WebRTC, RTSP, game streaming). Read the actual assigned port from `/run/puq/context.json` (`network.assigned_ports` / `assigned_ports`) and handle `POST /_puq/v1/events` (`type: "port.changed"`). See `docs/AppSDK/examples/puq-port-probe/` (category `Networking`) for a complete working example.
- **Logging (`Log Center`):** All `stdout` and `stderr` output from your containers (via Docker `json-file` driver) and lifecycle events from `puqnas-apps` are automatically synced into `Log Center` (`Applications` and `Docker Containers` categories in `@puq-logs`). Emit structured single-line logs (`RFC3339 [LEVEL] message`) to `stdout`/`stderr` and never log secrets or tokens.
- **Image Lifecycle & Repair/Reinstall:** Tag/label images cleanly (`puqnas.scope=app`, `io.puqnas.app.id=<id>`). Unused app images can be pruned manually in `App Center -> Container Images` or automatically by `Task Scheduler` (`sys-app-image-prune`), while `puqnas.scope=user` images are strictly protected. If an app's `@puq-apps/<id>/slots/*` directory or container is unexpectedly lost, `App Center` exposes `Repair / Reinstall` (`POST /api/v1/apps/{id}/repair`) to recreate slots, reload images, and restart the stack.
- **Hardware (`hardware`):**
  - `gpu.mode`: `"none"`, `"cdi-compute"` (shared CDI `/var/run/cdi/*.json`), `"wayland-seat"` (isolated per-output Wayland kiosk compositor on `HDMI-A-1`/`DP-1` with dedicated `/dev/input/by-id/*` & `/dev/snd`, allowing multiple apps on different monitors even on one GPU), or `"exclusive-kms"` (exclusive whole-GPU DRM master for low-latency gaming).
  - `usb_passthrough`: declare required classes (`video`, `serial`, `optical`, `hid`, `usb-raw`); `puqnas-apps` binds stable `vendor:product + serial` / `by-path` devices and re-attaches them on hot-plug.
- **`docker_access`:** Defaults to `"none"`. `"readonly"` allows GET inspection; `"user_scope"` allows managing `puqnas.scope=user` containers only; `"raw"` requires explicit admin password confirmation and audit logging.

---

## 9. Theme & `i18n` Integration

- Read `X-PUQ-Theme` (`light` / `dark`) and `X-PUQ-Language` on incoming requests, or subscribe to `theme.changed` / `locale.changed` events via `/_puq/v1/events`.
- Use CSS custom properties so your UI automatically matches PUQ-NAS Light and Dark themes (`--puq-bg`, `--puq-surface`, `--puq-text`, `--puq-border`, `--puq-accent`).
- Provide `locales/en.json` (and optional `locales/<lang>.json`) for manifest labels, config schema fields, tray actions, and scheduled task names.

---

## 10. Packaging & Pre-Flight Checklist

Package your app from its directory:
```bash
tar -czf hello-puq-app-1.0.0.puqapp puq-app.json compose.json locales assets
```

Before submitting or installing:
1. Validate `puq-app.json` against `docs/AppSDK/schema/puq-app.schema.json`.
2. Ensure `compose.json` is valid JSON, sets `io.puqnas.app.id` / `io.puqnas.app.role`, and does not mount host system paths.
3. Verify `primary_service` listens on `/run/puq/app.sock` and responds `200` on `GET /_puq/v1/health` and `GET /_puq/v1/activity`.
4. Verify all UI/code strings are strictly English (with translations in `locales/*.json`) and contain zero third-party proprietary NAS brand names.

---

## 11. Online Catalog Distribution (`index.json`)

Online **PUQ-NAS App Center** repositories use a self-contained `index.json` (validated against `sdk/schema/index.schema.json`) with **relative paths**:
- Official stable catalog (`main` branch): `https://raw.githubusercontent.com/puqcloud/puq-nas-apps/main/index.json`
- Dev / example catalog (`dev` branch): `https://raw.githubusercontent.com/puqcloud/puq-nas-apps/dev/index.json`
- Each app entry embeds `manifest` (`puq-app.json`), `compose` (`compose.json`), `locales`, and relative `icons` paths (`apps/<app_id>/assets/...`). `.puqapp` archives are used for offline `Manual Install`.

---

## 12. Background Tasks (`ZoneApps`), Schedules & Instant Close UI (`host.sock`)

Apps can report long-running background operations into the unified PUQ-NAS Job Queue (`zone=apps`) and register app-owned schedules over `/run/puq/host.sock` using the app's `Bearer` token:

### App Background Tasks (`/internal/app-api/v1/tasks`)
- `GET /internal/app-api/v1/tasks` — list tasks owned by the calling app.
- `POST /internal/app-api/v1/tasks` — create or upsert a task (`id`, `title`, `action`, `target`, `status`: `queued|running|completed|failed|cancelled`, `progress`: `0..100`, `message`). Mirrored automatically to `internal/jobs.Queue` under `ZoneApps`.
- `PATCH /internal/app-api/v1/tasks/{id}` — update progress, status, or error message for an app-owned task.

### App Schedules (`/internal/app-api/v1/schedules`)
- `GET /internal/app-api/v1/schedules` — list schedules registered by the calling app.
- `PUT /internal/app-api/v1/schedules/{name}` — create or update an app-owned schedule (`cron`, `action`, `enabled`, `payload`).
- `DELETE /internal/app-api/v1/schedules/{name}` — remove a registered schedule (all app schedules are also cleaned up automatically on uninstall).

### UI Standard (`Instant Close`)
- Modal dialogs for async actions must close immediately after validating input and dispatching the request, reporting progress via `ZoneApps` tasks and non-blocking toasts instead of full-window spinner overlays.

---

## 13. Native PUQ-NAS Frontend Stack, Desktop `postMessage` Bridge & Multi-Window SPA

Follow these patterns (established in the reference app `puq-nas-app-backup-center`) so every official `PUQ App` looks and behaves like a native system application:

### 13.1. UI Stack & Live Light/Dark Theme Sync (`useThemeSync`)
- Use **Vue 3 + TypeScript + Vite + Tailwind CSS v4 + `lucide-vue-next`**.
- Sync theme dynamically from the Web Desktop parent iframe (`window.parent.document.documentElement.dataset.theme` via `MutationObserver`) with fallback to `localStorage.getItem('puqnas_theme')` + `storage` listener, setting `document.documentElement.dataset.theme = 'light' | 'dark'`.
- Use the canonical `--puq-*` CSS token palette (`--puq-bg-window`, `--puq-bg-sidebar`, `--puq-bg-card`, `--puq-bg-panel`, `--puq-bg-input`, `--puq-bg-muted`, `--puq-bg-selected`, `--puq-border`, `--puq-border-strong`, `--puq-text`, `--puq-text-muted`, `--puq-accent`).

### 13.2. Web Desktop `postMessage` Bridge (`puq:toast` & `puq:open-window`)
- Never render layout-shifting inline alert banners inside app pages for transient feedback. Instead, send system toast popups to `DesktopToastHost`:
  ```ts
  window.parent.postMessage(
    { type: 'puq:toast', title: 'App Name', message: 'Saved.', kind: 'success', durationMs: 3600 },
    window.location.origin,
  )
  ```
  Supported `kind` values: `'success' | 'error' | 'warning' | 'info'`. Include a local floating overlay fallback when `window.parent === window` (standalone browser tab).
- To open another app or window from inside an iframe, post:
  ```ts
  window.parent.postMessage({ type: 'puq:open-window', appId, windowId, path }, window.location.origin)
  ```

### 13.3. Mandatory UX Polish & CRUD Completeness
- **Search inputs with leading icons:** Always apply `.puq-input-search { padding-left: 2rem !important; }` so placeholder text never overlaps the `<Search />` icon.
- **Spinning Refresh & Button Loaders:** All Refresh buttons must spin `<RefreshCw :class="{ 'animate-spin': refreshing }" />`; all async Save / Test / Delete / Action buttons must disable while in flight and show `<Loader2 class="animate-spin" />`.
- **Context-Specific Wizards & Full Edit (`PUT`):** Tailor creation wizards to the current section/device context with `#0077e6` wizard headers, and support editing (`PUT`) every user-created entity (devices, servers, destinations, tasks, templates).
- **Built-In `This PUQ-NAS` / `localhost` Guard:** Seed built-in local host entries automatically and protect them from deletion/modification (`403 Forbidden`); reject manual pairing of `localhost` / `127.0.0.1` / `::1` (`400 Bad Request`).

### 13.4. Multi-Window SPA Static Routing in Go
When a single embedded SPA serves both `/` and sub-window paths (e.g. `/restore/` or `/admin/`):
- Normalize any request containing `assets/` by stripping the prefix up to `assets/` so `./assets/*.js` resolves from both `/` and `/restore/`.
- Return `404` (never `index.html`) for missing static asset extensions (`.js`, `.css`, `.map`, `.svg`, `.png`, `.woff2`), and serve `index.html` with `Cache-Control: no-cache` for SPA routes.
