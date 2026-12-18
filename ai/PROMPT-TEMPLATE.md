# Ready-to-Use AI Agent Prompt Template

Give this prompt to any AI coding agent to build a compliant PUQ-NAS application:

```text
You are building a native PUQ-NAS application package (.puqapp).
Before writing any code, read:
1. https://github.com/puqcloud/puq-nas-apps (specifically ai/llms.txt and ai/AI-APP-BUILDER-GUIDE.md)
2. sdk/schema/puq-app.schema.json
3. ai/CHECKLIST.md
4. ai/templates/ (choose shared-service, shared-personal, or per-user-instance)

App Specification:
- App ID: puq-nas-app-<short-name>
- Execution Mode: <shared-service | shared-personal | per-user-instance>
- Purpose: <describe what the app should do>

Hard Requirements:
- Canonical JSON only (`package/puq-app.json`, `package/compose.json`, `package/locales/en.json`). No YAML.
- Target platform `linux/amd64`, image `puqcloud/puq-nas-app-<short-name>:1.0.0`.
- `primary_service` must listen on `/run/puq/app.sock` and implement `/_puq/v1/health`, `/_puq/v1/activity`, `/_puq/v1/state`, and `/_puq/v1/events`.
- Use relative URLs (`./...`) in HTML/JS, `X-PUQ-*` headers for auth/theme/language, and `storage_slots` / `folder_access` for storage.
- Strictly English-only in source code and UI strings, Clean-Room (zero third-party proprietary NAS brand names).
- Validate `package/puq-app.json` against `sdk/schema/puq-app.schema.json` and verify every item in `ai/CHECKLIST.md`.
```
