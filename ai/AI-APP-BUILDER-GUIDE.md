# AI App Builder Guide for PUQ-NAS (`.puqapp`)

This document is a deterministic engineering specification for AI coding agents building native **PUQ-NAS** applications. Follow every section strictly.

---

## 1. Repository & Package Layout

Create a repository named `puq-nas-app-<short-name>` with this exact layout:

```text
puq-nas-app-<short-name>/
├── src/                        # Application source code (Go, Node, Python, etc.)
├── Dockerfile                  # Multi-stage linux/amd64 Dockerfile with OCI + io.puqnas.app.* labels
├── package/                    # Everything that goes into <app_id>-<version>.puqapp
│   ├── puq-app.json            # Canonical manifest (validated against puq-app.schema.json)
│   ├── compose.json            # Canonical JSON Docker Compose file (NO YAML)
│   ├── locales/
│   │   └── en.json             # Required default English translation dictionary
│   └── assets/
│       ├── icon.svg            # Required: App Center store icon (<= 256 KiB)
│       ├── app-icon.svg        # Recommended: User window icon
│       └── admin-icon.svg      # Recommended: Admin window icon
├── LICENSE
└── README.md
```

---

## 2. Decision Tree: Choosing `execution_mode`

| Use Case | `execution_mode` | How Storage & Users Work |
| :--- | :--- | :--- |
| System service, media server, DB stack, network tool | `shared-service` | Single stack `puqapp-<id>`. Admin assigns `folder_access.shared_folders` (`/puq/shares/<id>`) at install time. |
| Single backend serving multiple NAS users | `shared-personal` | Single stack. Read `X-PUQ-User` / `X-PUQ-UID` headers on each request; store per-user data under `/puq/slots/<slot>/users/<uid>/`. |
| Isolated personal workspace per user (with Auto-Sleep) | `per-user-instance` | Dedicated stack `puqapp-<id>-u<uid>` per user. Set `instance_policy.default_idle_sleep_minutes`. |

---

## 3. Mandatory `primary_service` UDS Contract (`/run/puq/app.sock`)

`puqnas-gateway` and `puqnas-apps` communicate with your `primary_service` over Unix Domain Socket `/run/puq/app.sock` (permissions `0660` or `0666`). **Do NOT bind a TCP port for the web UI.**

### Required Endpoints on `app.sock`
1. `GET /_puq/v1/health` -> `200 {"status":"ok"}`
2. `GET /_puq/v1/activity` -> `200 {"busy":false,"active_sessions":0}` (set `"busy":true` during active jobs/streams so Auto-Sleep does not stop the container)
3. `GET /_puq/v1/state?uid=<uid>` -> `200 {"tray":{...},"widget":{...}}`
4. `POST /_puq/v1/events` -> `200 {"ok":true}` (receives `port.changed`, `shares.updated`, `locale.changed`, `theme.changed`, `display.switched`, `user.deleted`, `system.pre_shutdown`)
5. If `integrations.tray: true`: `POST /_puq/v1/tray/action` -> handles `{"uid":1000,"action":"..."}`
6. If `integrations.scheduled_tasks` is non-empty: `POST /_puq/v1/tasks/{task_id}/run` -> runs task

### Calling Host APIs (`/run/puq/host.sock`)
Read the bearer token from `PUQ_APP_TOKEN_FILE` (default `/run/puq/app.token`) and send HTTP requests over `/run/puq/host.sock` with header `Authorization: Bearer <token>` on **every** call (omitting it returns `401`). Also read `PUQ_SLOT_HOST_<SLOT_UPPER>` when host-side slot paths are needed:
- `POST /internal/app-api/v1/notifications` (`notifications.send`)
- `POST /internal/app-api/v1/tray/invalidate` (`desktop.tray`)
- `GET /internal/app-api/v1/users/current?uid=<uid>` (`users.read`)
- `GET /internal/app-api/v1/users/{uid}/mounts` (`shares.read`)
- `GET /internal/app-api/v1/storage/status` (`nas.storage.read`)
- `GET/POST/PATCH /internal/app-api/v1/tasks` & `GET/PUT/DELETE /internal/app-api/v1/schedules/{name}` (`scheduler.manage`)
- `/internal/app-api/v1/backup-provider/*` (`backup.provider`)

---

## 4. Web UI, Routing & Trusted Headers

- Your app is mounted at `https://<nas>:3035/app/<app_id>/`.
- **ALWAYS use relative paths** (`./api/items`, `./assets/app.js`) in HTML/JS/CSS. NEVER use root-relative `/api/...` or `/assets/...`.
- Read verified proxy headers injected by `puqnas-gateway`:
  - `X-PUQ-User`, `X-PUQ-UID`, `X-PUQ-GID`, `X-PUQ-Groups`
  - `X-PUQ-Role` (`admin` or `user`)
  - `X-PUQ-Window-Role` (`admin` or `user` — **use this with fallback to `X-PUQ-Role == "admin"`** to guard `/admin/` routes)
  - `X-PUQ-Language` (e.g. `en`)
  - `X-PUQ-Theme` (`light` or `dark`)
- Support both `light` and `dark` themes dynamically via `useThemeSync` (`window.parent.document.documentElement.dataset.theme` + `puqnas_theme` in `localStorage`) and `--puq-*` CSS variables.
- **Canonical Reference Implementation:** Follow `apps/puq-nas-app-backup-center` (`v1.0.3`): Vue 3 + TypeScript + Tailwind v4 + `lucide-vue-next` + Go + SQLite WAL + AES-256-GCM secret vault.
- Emit notifications via `window.parent.postMessage({ type: 'puq:toast', title, message, kind }, window.location.origin)` (with standalone floating overlay fallback) instead of layout-jumping inline banners.
- Apply `.puq-input-search { padding-left: 2rem !important; }` on icon search inputs, `animate-spin` on Refresh icons, `Loader2` spinners + `:disabled` on async action buttons, full `PUT` editing for all user-added entities, and `assets/*` prefix normalization for multi-window SPAs.
- **Mandatory Frontend Cache-Busting & Versioned Asset Filenames:** Configure `vite.config.ts` so every `npm run build` emits version-and-build-stamped asset filenames (`assets/[name]-v${appVersion}-${buildStamp}-[hash].js`, `.css`, `.[ext]`) and injects `<meta name="puqnas-ui-version" content="${appVersion}" />` + `<meta name="puqnas-build-id" content="${appVersion}-${buildStamp}" />` into `index.html`. Serve `index.html` / SPA HTML fallbacks and dynamic `/api/v1/locales/*` with `Cache-Control: no-store, no-cache, must-revalidate, max-age=0`, `Pragma: no-cache`, `Expires: 0`, and serve versioned `assets/*` bundles with `Cache-Control: public, max-age=31536000, immutable` so browsers always load updated scripts without `Shift+Reload`.

---

## 5. `Dockerfile` & `compose.json` Rules

### `Dockerfile`
- Build for `linux/amd64`.
- Multi-stage frontend `web-builder` stages MUST declare `ARG APP_VERSION` and `ENV VITE_APP_VERSION=${APP_VERSION}` before `RUN npm run build`, and local `src/static/` syncs must wipe old `src/static/assets` first so stale chunks never accumulate.
- Include required labels:
```dockerfile
LABEL io.puqnas.app.id="puq-nas-app-<name>" \
      io.puqnas.app.role="primary" \
      org.opencontainers.image.title="<App Name>" \
      org.opencontainers.image.licenses="GPL-3.0-or-later"
```

### `compose.json`
- Valid JSON only.
- Image format: `puqcloud/<app_id>:<version>` (exact pinned version, NEVER `:latest` in release).
- Every service MUST have `"labels": { "io.puqnas.app.id": "<app_id>", "io.puqnas.app.role": "primary" | "auxiliary" }`.
- Multi-container apps (e.g. `web` + `db` + `worker`) should use a **single Docker image** with different `command` flags (e.g. `["-mode=db"]`), or separate images all carrying `io.puqnas.app.id`.
- Auxiliary services MUST NOT publish host ports or mount `/run/puq/*`.
- Always include a `healthcheck` on `primary_service` calling `/_puq/v1/health` over `/run/puq/app.sock`.

---

## 6. External Ports & Runtime Context (`/run/puq/context.json`)

If your app needs direct TCP/UDP ports (e.g. streaming, game server):
1. Declare them in `puq-app.json` under `ports[]` (`id`, `protocol`, `container_port`, `default_host_port`, `configurable: true`).
2. Read the actual assigned port from `/run/puq/context.json` (`network.assigned_ports`) on startup and on `port.changed` events via `/_puq/v1/events`.

---

## 7. Forbidden Patterns (Common Agent Mistakes)

- **NEVER** create `puq-app.yaml` or `compose.yaml` — JSON only.
- **NEVER** hardcode `/mnt/...`, `/home/...`, host ports, or passwords.
- **NEVER** embed `<script>`, `javascript:`, `<foreignObject>`, or `on*=` attributes in `.svg` icons.
- **NEVER** write non-English strings in source code, `puq-app.json`, or `locales/en.json`.
- **NEVER** mention third-party proprietary NAS brand names.
- **NEVER** bind `0.0.0.0:8080` for the web UI instead of `/run/puq/app.sock`.

---

## 8. Catalog Distribution, Build & Verification Checklist

- **Online App Center:** Apps are distributed via a self-contained `index.json` (`sdk/schema/index.schema.json`) in `puq-nas-apps` (`main` branch for stable, `dev` branch for development/examples). All icon paths are relative (`apps/<app_id>/assets/*.svg`), and `manifest`, `compose`, and `locales` are embedded directly in `index.json`.
- **Offline `Manual Install`:** Package `package/` as `<app_id>-<version>.puqapp` via `puq-nas-apps-ops/scripts/pack-puqapp.sh`.
- **Required Pre-Release Verification:**
  1. Run Cyrillic & Clean-Room grep checks (`0` matches).
  2. Run `cd web && npm test -- --run && npm run build` and sync `dist/*` into `src/static/`.
  3. Run `cd src && go test -race -count=1 ./...`.
  4. Run `./scripts/validate-app.sh`, `./scripts/pack-puqapp.sh`, and `./scripts/sync-to-catalog.sh <app_dir> --dev` in `puq-nas-apps-ops`.
  5. Build & push `linux/amd64` Docker image (`docker build --network=host` when building over remote SSH to avoid bridge NAT stalls).
  6. Verify live on `VM 4000` (API E2E + Playwright visual screenshot audit) and pre-pull/stage on `ZBOOK` without rebooting.
