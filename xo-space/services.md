<!-- quirq-wiki-generated repo=xo-space dir=services -->

# xo-space / services

Source: [services](https://github.com/quirq-ai/xo-space/tree/main/services) in [xo-space](https://github.com/quirq-ai/xo-space).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### background.py

What each long-running background task of this server is doing. Classes: `_Record`.
Functions: `redact`, `describe`, `register`, `tick_started`, `tick_succeeded`,
`tick_failed`, `snapshot`, `reset_for_tests`.

[`services/background.py`](https://github.com/quirq-ai/xo-space/blob/main/services/background.py) · code · 4895 bytes

### branding.py

Workspace display name and logo, saved together as one atomic setting. Classes:
`BrandingError`. Functions: `get_branding`, `save_branding`, `get_logo`.

[`services/branding.py`](https://github.com/quirq-ai/xo-space/blob/main/services/branding.py) · code · 6401 bytes

### errors.py

The typed failure the Space services raise. Classes: `ServiceError`. Built with FastAPI.

[`services/errors.py`](https://github.com/quirq-ai/xo-space/blob/main/services/errors.py) · code · 750 bytes

### git_clone.py

Run `git clone --progress` and say what it is doing, and why it failed. Classes:
`CloneProgress`, `GitCloneResult`. Functions: `run_git_clone`, `clone_options`, `scrub`,
`classify_failure`, `failure_detail`.

[`services/git_clone.py`](https://github.com/quirq-ai/xo-space/blob/main/services/git_clone.py) · code · 15419 bytes

### git_safe.py

XO's own git commands, through the one executor (`utils.commands.run`), and the parsers for
what they print. Classes: `GitFailed`, `Entry`, `Change`. Functions: `git`, `git_sync`,
`git_streaming`, `git_bytes`, `git_out`, `version`, `relative_paths`, `default_branch`, and
6 more.

[`services/git_safe.py`](https://github.com/quirq-ai/xo-space/blob/main/services/git_safe.py) · code · 14417 bytes

### loop_watchdog.py

Name what blocks the event loop. Classes: `Stall`, `LoopWatchdog`. Functions: `threshold_s`,
`start`, `stop`, `current`.

[`services/loop_watchdog.py`](https://github.com/quirq-ai/xo-space/blob/main/services/loop_watchdog.py) · code · 5748 bytes

### media_info.py

What a client needs to lay out a file before its bytes arrive: an image's width, height and
average colour (`tint`). Functions: `image_info`.

[`services/media_info.py`](https://github.com/quirq-ai/xo-space/blob/main/services/media_info.py) · code · 2818 bytes

### periodic.py

The one loop skeleton behind the background pollers. Functions: `run_forever`.

[`services/periodic.py`](https://github.com/quirq-ai/xo-space/blob/main/services/periodic.py) · code · 1928 bytes

### project_clones.py

Clone jobs: `POST /api/xo-projects with "wait": false`. Classes: `CloneJob`. Functions:
`start_clone`, `clone_status`, `cancel_clone`, `shutdown`.

[`services/project_clones.py`](https://github.com/quirq-ai/xo-space/blob/main/services/project_clones.py) · code · 6904 bytes

### project_management.py

Clone and remove local projects. Classes: `CloneError`, `CloneRequest`. Functions:
`removal_status`, `on_removing`, `remove_project`, `prepare_clone`, `clone_project`,
`run_clone`.

[`services/project_management.py`](https://github.com/quirq-ai/xo-space/blob/main/services/project_management.py) · code · 30650 bytes

### setup_status.py

Read-only identity checks for Setup, using the existing auth transports. Functions:
`snapshot`.

[`services/setup_status.py`](https://github.com/quirq-ai/xo-space/blob/main/services/setup_status.py) · code · 3044 bytes

### telemetry_sources.py

Telemetry source configuration behind the Agents tab's Configure page. Classes:
`UnknownTelemetrySource`, `InvalidTelemetryPath`, `_Source`. Functions:
`disabled_source_ids`, `describe_source`, `list_sources`, `save_source`.

[`services/telemetry_sources.py`](https://github.com/quirq-ai/xo-space/blob/main/services/telemetry_sources.py) · code · 5940 bytes

### theme.py

The workspace's saved visual theme, separate from its name and logo. Classes: `ThemeError`.
Functions: `get_theme`, `save_theme`.

[`services/theme.py`](https://github.com/quirq-ai/xo-space/blob/main/services/theme.py) · code · 2427 bytes

### timestamps.py

Timestamp helpers shared by the Space packages. Functions: `now_iso`, `parse_ts`, `aware`,
`iso`.

[`services/timestamps.py`](https://github.com/quirq-ai/xo-space/blob/main/services/timestamps.py) · code · 1554 bytes

### usage_sync.py

usage_sync.py: Daily usage sync to xo-swarm-api. Functions: `usage_reporting_status`,
`start_usage_sync_scheduler`. Built with FastAPI.

[`services/usage_sync.py`](https://github.com/quirq-ai/xo-space/blob/main/services/usage_sync.py) · code · 19994 bytes

### xo_manifest.py

xo.json — agent capability + live-status manifest. Functions: `own_oauth`,
`build_static_manifest`, `write_static_manifest`, `patch_status`, `seed_agent_status`.

[`services/xo_manifest.py`](https://github.com/quirq-ai/xo-space/blob/main/services/xo_manifest.py) · code · 9010 bytes

### xo_structure.py

The canonical `.xo/` directory every xo-project carries. Classes: `EnsureReport`. Functions:
`empty_documents`, `ensure_xo_structure`, `ensure_xo_structure_if_changed`.

[`services/xo_structure.py`](https://github.com/quirq-ai/xo-space/blob/main/services/xo_structure.py) · code · 11642 bytes

_Generated 2026-12-23 12:48 UTC from `main`._
