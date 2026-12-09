<!-- quirq-wiki-generated repo=xo-space dir=routers -->

# xo-space / routers

Source: [routers](https://github.com/quirq-ai/xo-space/tree/main/routers) in [xo-space](https://github.com/quirq-ai/xo-space).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### __init__.py

Routers package for FastAPI endpoint modules. Built with FastAPI.

[`routers/__init__.py`](https://github.com/quirq-ai/xo-space/blob/main/routers/__init__.py) · code · 52 bytes

### advisory.py

`/api/advisory`: the space advisory's snapshot. Defines the `router` application object.
Functions: `snapshot`.

[`routers/advisory.py`](https://github.com/quirq-ai/xo-space/blob/main/routers/advisory.py) · code · 1475 bytes

### branding.py

Branding settings for the workspace Setup page. Defines the `router` application object.
HTTP routes: `GET /logo`. Functions: `get_branding`, `save_branding`, `get_logo`.

[`routers/branding.py`](https://github.com/quirq-ai/xo-space/blob/main/routers/branding.py) · code · 1779 bytes

### browser_guard.py

Which browser requests may change things in Space. Classes: `RecordTransportClient`,
`BrowserWriteGuard`. Functions: `add_forwarding_middleware`, `is_loopback_peer`,
`origin_allowed`, `write_allowed`, `add_browser_write_guard`, `websocket_allowed`,
`coder_host_suffix`, `read_host_allowed`, and 1 more.

[`routers/browser_guard.py`](https://github.com/quirq-ai/xo-space/blob/main/routers/browser_guard.py) · code · 14491 bytes

### runtime_scope.py

The per-runtime prefix `/api/chat/runtimes/{name} and the checks of its {name}`. Functions:
`known_runtime`, `installed_runtime`, `unsupported`.

[`routers/runtime_scope.py`](https://github.com/quirq-ai/xo-space/blob/main/routers/runtime_scope.py) · code · 1360 bytes

### schedules.py

`/api/schedules*` — fixed-interval command jobs (local layer). Defines the `router`
application object. HTTP routes: `GET /api/schedules`, `GET /api/schedules/time-zone`, `PUT
/api/schedules/time-zone`, `POST /api/schedules`, `GET /api/schedules/{job_id}`, `PUT
/api/schedules/{job_id}`, and 3 more.

[`routers/schedules.py`](https://github.com/quirq-ai/xo-space/blob/main/routers/schedules.py) · code · 7891 bytes

### space.py

Space: the local workspace knowledge graph. Defines the `router` application object. HTTP
routes: `GET /server/status`, `GET /setup/status`, `POST /server/stop`, `POST
/server/restart`, `GET /update/status`, `POST /update/apply`, and 1 more. Functions:
`space_server_status`, `space_setup_status`, `space_server_stop`, `space_server_restart`,
`space_update_status`, `space_update_apply`, `session_prompts_data`, `mount_space`.

[`routers/space.py`](https://github.com/quirq-ai/xo-space/blob/main/routers/space.py) · code · 9184 bytes

### telemetry_sources.py

`/api/telemetry/sources`: what the Agents tab's Configure page reads and writes. Defines the
`router` application object. HTTP routes: `GET /sources`, `PUT /sources/{source_id}`.
Classes: `SourceUpdate`. Functions: `list_sources`, `update_source`.

[`routers/telemetry_sources.py`](https://github.com/quirq-ai/xo-space/blob/main/routers/telemetry_sources.py) · code · 2437 bytes

### theme.py

Theme settings for the workspace Setup page. Defines the `router` application object.
Classes: `ThemeBody`. Functions: `get_theme`, `save_theme`.

[`routers/theme.py`](https://github.com/quirq-ai/xo-space/blob/main/routers/theme.py) · code · 1167 bytes

### xo_data.py

`/xo/*.json` — Space's three data payloads, served from disk. Defines the `router`
application object. HTTP routes: `GET /space.json`, `GET /dashboard.json`, `GET
/sessions.json`. Functions: `space_json`, `dashboard_json`, `sessions_json`.

[`routers/xo_data.py`](https://github.com/quirq-ai/xo-space/blob/main/routers/xo_data.py) · code · 2720 bytes

_Generated 2026-12-09 19:32 UTC from `main`._
