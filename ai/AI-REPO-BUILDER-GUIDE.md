# AI Repository Builder Guide for PUQ-NAS (`index.json`)

This guide instructs AI coding agents and third-party developers on how to build, validate, and host a custom **PUQ-NAS App Repository** (`Package Source`) that is 100% compatible with **PUQ-NAS App Center**.

---

## 1. Repository Architecture

A PUQ-NAS App Repository is a **self-contained static directory** served over `https://`. It does **not** require a backend server, database, or release archive hosting.

All paths inside `index.json` are **relative** to the `index.json` URL. Because `index.json` embeds each app's `manifest` (`puq-app.json`), `compose` (`compose.json`), and `locales`, PUQ-NAS installs apps in a single step directly from `index.json` + Docker registry images.

### Required Directory Layout

```text
my-puq-nas-repo/
├── index.json                      # Generated catalog index (validated against index.schema.json)
└── apps/
    └── <app_id>/                   # One directory per application (matches manifest.id)
        ├── puq-app.json            # Canonical app manifest (validated against puq-app.schema.json)
        ├── compose.json            # Canonical JSON Docker Compose definition
        ├── locales/
        │   ├── en.json             # Required English translation dictionary
        │   └── <lang>.json         # Optional additional languages
        └── assets/
            ├── icon.svg            # Required App Center store icon (<= 256 KiB)
            ├── app-icon.svg        # Optional user window icon
            └── admin-icon.svg      # Optional admin window icon
```

---

## 2. Canonical `index.json` Format

Validate against [`sdk/schema/index.schema.json`](../sdk/schema/index.schema.json).

```json
{
  "schema_version": "1.0",
  "repository": {
    "id": "my-community-repo",
    "name": "My Community PUQ Apps",
    "description": "Third-party applications for PUQ-NAS App Center.",
    "maintainer": "Your Name or Org",
    "channel": "stable"
  },
  "updated_at": "2026-12-17T23:30:00Z",
  "apps": [
    {
      "id": "puq-nas-app-my-tool",
      "updated_at": "2026-12-17T23:30:00Z",
      "source_url": "https://github.com/myorg/puq-nas-app-my-tool",
      "icons": {
        "package": "apps/puq-nas-app-my-tool/assets/icon.svg",
        "main": "apps/puq-nas-app-my-tool/assets/app-icon.svg",
        "admin": "apps/puq-nas-app-my-tool/assets/admin-icon.svg"
      },
      "manifest": { "...": "full contents of apps/puq-nas-app-my-tool/puq-app.json" },
      "compose": { "...": "full contents of apps/puq-nas-app-my-tool/compose.json" },
      "locales": {
        "en": { "...": "full contents of apps/puq-nas-app-my-tool/locales/en.json" }
      }
    }
  ]
}
```

### Key Rules for `index.json`
1. **No hardcoded host URLs inside `apps[].icons`:** Always use relative paths `apps/<app_id>/assets/<file>.svg`. PUQ-NAS resolves them against the URL of `index.json`.
2. **`repository.channel`:** Use `"stable"` on your `main` branch and `"dev"` on your `dev` branch.
3. **Pinned Docker image tags:** In `compose.json`, always pin exact version tags (e.g. `myorg/puq-nas-app-my-tool:1.0.0`) for `"stable"`, and `:dev` (with `"beta": true` in `manifest`) for `"dev"`.
4. **Safe SVG icons:** Maximum 256 KiB each; must never contain `<script>`, `javascript:`, `<foreignObject>`, or inline `on*=` attributes.

---

## 3. Generator Script (`build-index.py`)

Drop this self-contained Python 3 script into your repository to validate all apps and generate `index.json`:

```python
#!/usr/bin/env python3
import datetime, glob, json, os, sys
from jsonschema import Draft202012Validator

# Download schemas from https://raw.githubusercontent.com/puqcloud/puq-nas-apps/main/sdk/schema/
with open("schemas/puq-app.schema.json", "r", encoding="utf-8") as f:
    app_val = Draft202012Validator(json.load(f))
with open("schemas/index.schema.json", "r", encoding="utf-8") as f:
    idx_val = Draft202012Validator(json.load(f))

now_iso = datetime.datetime.now(datetime.timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")
entries = []

for name in sorted(os.listdir("apps")):
    app_dir = os.path.join("apps", name)
    if not os.path.isdir(app_dir):
        continue
    with open(os.path.join(app_dir, "puq-app.json"), "r", encoding="utf-8") as f:
        manifest = json.load(f)
    errs = list(app_val.iter_errors(manifest))
    if errs:
        sys.exit(f"Schema error in {name}/puq-app.json: {errs[0].message}")
    app_id = manifest["id"]
    if app_id != name:
        sys.exit(f"Directory '{name}' must match manifest id '{app_id}'")
    with open(os.path.join(app_dir, "compose.json"), "r", encoding="utf-8") as f:
        compose = json.load(f)
    locales = {}
    for loc in sorted(glob.glob(os.path.join(app_dir, "locales", "*.json"))):
        lang = os.path.splitext(os.path.basename(loc))[0]
        with open(loc, "r", encoding="utf-8") as f:
            locales[lang] = json.load(f)
    icons = {"package": f"apps/{app_id}/{manifest.get('icon') or 'assets/icon.svg'}"}
    for win in manifest.get("windows", []):
        if win.get("icon"):
            icons[win["id"]] = f"apps/{app_id}/{win['icon']}"
    entries.append({
        "id": app_id,
        "updated_at": now_iso,
        "icons": icons,
        "manifest": manifest,
        "compose": compose,
        "locales": locales,
    })

index_doc = {
    "schema_version": "1.0",
    "repository": {
        "id": "my-community-repo",
        "name": "My Community PUQ Apps",
        "description": "Third-party applications for PUQ-NAS App Center.",
        "maintainer": "Your Name",
        "channel": "stable",
    },
    "updated_at": now_iso,
    "apps": entries,
}
idx_errs = list(idx_val.iter_errors(index_doc))
if idx_errs:
    sys.exit(f"Index schema error: {idx_errs[0].message}")

with open("index.json", "w", encoding="utf-8") as f:
    json.dump(index_doc, f, indent=2)
    f.write("\n")
print(f"Generated index.json with {len(entries)} app(s).")
```

---

## 4. Hosting & Connecting in PUQ-NAS

PUQ-NAS requires **`https://`** URLs for all `Package Sources` (plain `http://` and localhost/private IPs are rejected by security validation).

| Hosting Option | Example `index.json` URL |
| :--- | :--- |
| **GitHub (`main` branch)** | `https://raw.githubusercontent.com/<org>/<repo>/main/index.json` |
| **GitHub (`dev` branch)** | `https://raw.githubusercontent.com/<org>/<repo>/dev/index.json` |
| **GitLab** | `https://<gitlab-host>/<group>/<repo>/-/raw/main/index.json` |
| **Static HTTPS / Cloudflare Pages / Nginx** | `https://apps.example.com/index.json` |

### Connecting the Repository in PUQ-NAS
1. Open **App Center -> Settings -> Package Sources**.
2. Click **Add**.
3. Enter a display **Name** and the HTTPS **Location** URL to `index.json`.
4. Click **Refresh** in App Center — all apps from the repository appear under the **Community** tab.

---

## 5. Ready-to-Use AI Prompt for Creating a Repository

```text
Create a PUQ-NAS App Repository (Package Source) compatible with PUQ-NAS App Center.
Read first:
1. https://github.com/puqcloud/puq-nas-apps (ai/AI-REPO-BUILDER-GUIDE.md and ai/AI-APP-BUILDER-GUIDE.md)
2. sdk/schema/index.schema.json and sdk/schema/puq-app.schema.json

Requirements:
- Directory layout: index.json + apps/<app_id>/{puq-app.json,compose.json,locales/en.json,assets/*.svg}.
- All JSON files must be valid canonical JSON (no YAML).
- All icon paths in index.json must be relative (apps/<app_id>/assets/...).
- Validate every puq-app.json against puq-app.schema.json and the generated index.json against index.schema.json.
- Strictly English-only in all files and Clean-Room (zero third-party proprietary NAS brand names).
```

---

## 6. Repository Pre-Flight Checklist

- [ ] `index.json` is at the repository root and validates against `sdk/schema/index.schema.json`.
- [ ] Every directory under `apps/<app_id>/` matches `manifest.id`.
- [ ] Every `puq-app.json` validates against `sdk/schema/puq-app.schema.json`.
- [ ] Every `icons` value is a relative path (`apps/<app_id>/assets/...`) pointing to an existing SVG/PNG (`<= 256 KiB`, no scripts).
- [ ] No YAML files and no hardcoded host URLs inside `icons`.
- [ ] Hosted over `https://` with valid TLS certificate.
