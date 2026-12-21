<!-- quirq-wiki-generated repo=xo-space dir=services/cowork_agent -->

# xo-space / services/cowork_agent

Source: [services/cowork_agent](https://github.com/quirq-ai/xo-space/tree/main/services/cowork_agent) in [xo-space](https://github.com/quirq-ai/xo-space).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### __init__.py

Support modules for the cowork_agent router package.

[`services/cowork_agent/__init__.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/__init__.py) · code · 200 bytes

### coder_identity.py

Who and where we are: the Space id (`XO_SPACE_ID`, on Coder and off) and the workspace name
and owner Coder reports when it runs the pod. Functions: `xo_space_id`, `workspace_id`,
`workspace_name`, `owner_name`, `space_id`, `resolve_user_id`, `is_placeholder_user_id`.

[`services/cowork_agent/coder_identity.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/coder_identity.py) · code · 2380 bytes

### file_history.py

Moved to services.project_files.history; this import path stays valid.

[`services/cowork_agent/file_history.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/file_history.py) · code · 172 bytes

### github_poller.py

The GitHub issue and pull request poller: a standalone loop, deliberately not a watcher
sink. Classes: `_Budget`, `PollOutcome`. Functions: `poller_enabled`,
`poll_interval_seconds`, `max_pages`, `warn_repo_threshold`, `reset_state`,
`budget_snapshot`, `observe_rate`, `auth_detect_enabled`, and 6 more.

[`services/cowork_agent/github_poller.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/github_poller.py) · code · 29255 bytes

### helpers.py

Stateless utility helpers shared across the bridge. Functions: `ms_to_iso`, `iso_now`,
`short_id`, `normalize_agent_id`, `parse_jsonl`, `strip_workspace_preamble`, `derive_title`,
`derive_title_native_claude`. Built with FastAPI.

[`services/cowork_agent/helpers.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/helpers.py) · code · 7858 bytes

### local_state.py

Moved to services.storage.paths; this import path stays valid.

[`services/cowork_agent/local_state.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/local_state.py) · code · 156 bytes

### opentelemetry_exporter.py

OpenTelemetry GenAI Semantic Conventions & OTLP Exporter implementation. Functions:
`build_otel_genai_spans`, `format_otlp_resource_spans`, `export_otlp_traces`,
`async_export_otlp_traces`. Built with FastAPI.

[`services/cowork_agent/opentelemetry_exporter.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/opentelemetry_exporter.py) · code · 12722 bytes

### project_layout.py

Canonical project layout for //. Functions: `xo_projects_root`, `workspace_xo_dir`,
`workspace_runtime_dir`, `workspace_sessions_dir`, `workspace_timeline_path`,
`xo_runtime_root`, `runtime_dir`, `runtime_sessions_dir`, and 29 more.

[`services/cowork_agent/project_layout.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/project_layout.py) · code · 32514 bytes

### providers_status_lib.py

Shared building blocks for /providers/status. Functions: `read_xo_models`, `leaf_enabled`,
`parse_env_file`, `codex_oauth_connected`, `claude_auth_status`, `claude_oauth_connected`,
`build_providers_status`.

[`services/cowork_agent/providers_status_lib.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/providers_status_lib.py) · code · 8669 bytes

### quirq_catalog.py

Read-only, privacy-aware catalog of machine-local Quirq state. Functions: `quirq_catalog`.

[`services/cowork_agent/quirq_catalog.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/quirq_catalog.py) · code · 28749 bytes

### runtime_config.py

Validated machine-local runtime configuration and diagnostics. Functions: `restart_mode`,
`native_restart_pid`, `runtime_config_file`, `root_config_file`, `effective_settings`,
`saved_settings`, `configured_settings`, `secrets_restart_required`, and 11 more.

[`services/cowork_agent/runtime_config.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/runtime_config.py) · code · 26694 bytes

### scopes.py

Centralised scope→handle resolution for the BFF layer. Classes: `ScopeNotFound`,
`SecretsScope`, `_XoReader`, `VisualizerScope`, `WorkspaceVisualizerScope`,
`WorkitemRollup`. Functions: `resolve_scope`.

[`services/cowork_agent/scopes.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/scopes.py) · code · 22520 bytes

### self_update.py

Self-update for the xo-space checkout, via git. Classes: `UpdateError`. Functions:
`check_update_status`, `apply_update`.

[`services/cowork_agent/self_update.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/self_update.py) · code · 6735 bytes

### session_transcript.py

A session as a flat chat transcript: title plus role/content bubbles. Classes:
`SessionNotFound`. Functions: `truncate_title`, `build_transcript`, `load_transcript`.

[`services/cowork_agent/session_transcript.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/session_transcript.py) · code · 3959 bytes

### skill_catalog.py

On-demand skill install catalog. Classes: `UnknownSkillError`, `InstallInProgressError`,
`ScopeUnsupportedError`. Functions: `load_catalog`, `install`, `install_startup_skills`.

[`services/cowork_agent/skill_catalog.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/skill_catalog.py) · code · 17070 bytes

### skill_installer.py

Bundled-skill installer. Classes: `SkillCopyRefused`. Functions: `install_xo_skills`,
`link_global_skill`, `inside`, `canonical_dir`, `link_project_skill`, `check_copyable`,
`copy_skill`.

[`services/cowork_agent/skill_installer.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/skill_installer.py) · code · 12975 bytes

### skill_inventory.py

The skills a project's agents load, read where each runtime loads them (`GET /api/xo-
projects/{project_id}/skills`). Classes: `Runtime`. Functions: `runtimes`, `problem`,
`read_skill`, `scan_root`, `shown`, `sources_file`, `load_sources`, `listing`.

[`services/cowork_agent/skill_inventory.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/skill_inventory.py) · code · 8697 bytes

### skill_sources.py

Skills installed from a GitHub repo: preview, then install. Classes: `SkillSourceRefused`.
Functions: `parse_repo`, `previews_dir`, `find_skills`, `preview`, `install`.

[`services/cowork_agent/skill_sources.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/skill_sources.py) · code · 14560 bytes

### xo_cowork_state.py

Quirq machine-local UI/installation state. Functions: `get_state`, `update_state`.

[`services/cowork_agent/xo_cowork_state.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/xo_cowork_state.py) · code · 2499 bytes

_Generated 2026-12-21 13:41 UTC from `main`._
