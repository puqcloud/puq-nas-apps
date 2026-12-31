# Pre-Flight Checklist for PUQ-NAS Applications

Every item must pass before packaging `<app_id>-<version>.puqapp`:

- [ ] **ID & Naming:** `id` matches `^[a-z][a-z0-9-]{1,48}$` (e.g. `puq-nas-app-<name>`).
- [ ] **JSON Only:** `package/puq-app.json`, `package/compose.json`, and `package/locales/en.json` are valid JSON (no YAML files).
- [ ] **Schema Valid:** `package/puq-app.json` passes `sdk/schema/puq-app.schema.json` (Draft 2020-12) with zero errors.
- [ ] **Compose Labels & Image:** Every service in `compose.json` has `io.puqnas.app.id == <app_id>`, `primary_service` has `io.puqnas.app.role == "primary"`, and release images pin exact `:<version>` (not `:latest` or `:dev`).
- [ ] **Dockerfile:** Targets `linux/amd64`, sets `io.puqnas.app.id`, `io.puqnas.app.role`, `org.opencontainers.image.title`, and `org.opencontainers.image.licenses`.
- [ ] **UDS Endpoints:** `primary_service` listens on `/run/puq/app.sock` and implements `/_puq/v1/health`, `/_puq/v1/activity`, `/_puq/v1/state`, and `/_puq/v1/events`.
- [ ] **Graceful Shutdown:** Handles `SIGTERM` cleanly within 10 seconds.
- [ ] **Relative UI Paths:** All frontend asset/API requests use `./...`, never `/...`.
- [ ] **Frontend Cache-Busting:** Vite emits version-stamped assets (`assets/[name]-v<version>-<stamp>-[hash].*`) and `index.html` is served with `Cache-Control: no-store, no-cache, must-revalidate, max-age=0`.
- [ ] **Icons Safe:** `assets/icon.svg` (and any `windows[].icon`) exist, are `<= 256 KiB`, and contain no `<script>`, `javascript:`, `<foreignObject>`, or `on*=` attributes.
- [ ] **English & Clean-Room:** All code, manifests, and UI strings are strictly English-only with zero third-party proprietary NAS brand names.
