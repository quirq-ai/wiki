<!-- quirq-wiki-generated repo=xo-space dir=services/cowork_agent/adapters/claude_code -->

# xo-space / services/cowork_agent/adapters/claude_code

Source: [services/cowork_agent/adapters/claude_code](https://github.com/quirq-ai/xo-space/tree/main/services/cowork_agent/adapters/claude_code) in [xo-space](https://github.com/quirq-ai/xo-space).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### __init__.py

Empty file `__init__.py` in the source tree. It is present (often as a placeholder or
`.gitkeep` stand-in) but contains no content to describe.

[`services/cowork_agent/adapters/claude_code/__init__.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/claude_code/__init__.py) · empty · 0 bytes

### _project_encoding.py

Claude Code's encoding of a working directory into its transcript folder name. Functions:
`encode_path`.

[`services/cowork_agent/adapters/claude_code/_project_encoding.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/claude_code/_project_encoding.py) · code · 1510 bytes

### adapter.py

claude's adapter class: its name, its manifest, and the auth rules every spawned `claude
runs with (cli_env() for the /providers/status` probe, `apply_auth` for storm's runtime and
remote control). Classes: `ClaudeCodeAdapter`. Functions: `config_dir`, `config_file`.

[`services/cowork_agent/adapters/claude_code/adapter.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/claude_code/adapter.py) · code · 6176 bytes

### agents.py

claude_code agents capability. Functions: `list_agents`, `create_agent`, `get_detail`,
`patch`, `delete`.

[`services/cowork_agent/adapters/claude_code/agents.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/claude_code/agents.py) · code · 7971 bytes

### channels_status.py

Claude Code channels-status view. Functions: `build_status_view`, `get_channels_status`.

[`services/cowork_agent/adapters/claude_code/channels_status.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/claude_code/channels_status.py) · code · 1390 bytes

### models.py

claude_code model listing (/api/models). Functions: `model_rows`, `list_models`. Built with
FastAPI.

[`services/cowork_agent/adapters/claude_code/models.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/claude_code/models.py) · code · 1667 bytes

### models_status.py

Claude Code models-status view. Functions: `build_status_view`, `fetch_raw_status`,
`get_models_status`.

[`services/cowork_agent/adapters/claude_code/models_status.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/claude_code/models_status.py) · code · 3600 bytes

### oneshot_prompt.py

Capability `oneshot_prompt`: one tool-free claude completion (storm ch 01 §4.7, ch 10 §8).
Classes: `ClaudeOneshot`. Functions: `build_argv`, `oneshot`.

[`services/cowork_agent/adapters/claude_code/oneshot_prompt.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/claude_code/oneshot_prompt.py) · code · 5244 bytes

### persona_import.py

claude_code's `persona_import` capability: the agents the person already wrote for Claude
Code, offered for a one-time copy into XO's agent files. Functions: `candidates`, `convert`.

[`services/cowork_agent/adapters/claude_code/persona_import.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/claude_code/persona_import.py) · code · 5810 bytes

### providers_status.py

Claude-code providers-status adapter. Functions: `get_providers_status`.

[`services/cowork_agent/adapters/claude_code/providers_status.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/claude_code/providers_status.py) · code · 2867 bytes

### remote_control.py

claude_code Remote Control lifecycle. Functions: `native_login_present`,
`ensure_gates_seeded`, `status`, `start`, `stop`. Built with FastAPI.

[`services/cowork_agent/adapters/claude_code/remote_control.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/claude_code/remote_control.py) · code · 13280 bytes

### session_prompts.py

Per-turn user prompts for one Claude Code session (Space detail view). Functions:
`collect_session_prompts`.

[`services/cowork_agent/adapters/claude_code/session_prompts.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/claude_code/session_prompts.py) · code · 6988 bytes

### session_telemetry.py

Read-only Space session telemetry for the Claude Code runtime. Functions:
`collect_session_telemetry`, `start_daemon`, `stop_daemon`.

[`services/cowork_agent/adapters/claude_code/session_telemetry.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/claude_code/session_telemetry.py) · code · 4624 bytes

### sessions.py

Claude Code sessions capability. Functions: `enrich_project_session`, `resolve_native_file`,
`list_native_sessions`, `owns_session`, `get_messages`, `set_session_directory`.

[`services/cowork_agent/adapters/claude_code/sessions.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/claude_code/sessions.py) · code · 5392 bytes

### turn_usage.py

Capability `turn_usage`: at boot, recount a turn's tokens from its raw log when the server
died mid-turn. Functions: `usage_of`.

[`services/cowork_agent/adapters/claude_code/turn_usage.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/claude_code/turn_usage.py) · code · 1859 bytes

### usage.py

Claude Code usage — discovery + parser + dashboard aggregator. Functions:
`get_session_files`, `parse_file`, `aggregate_for_dashboard`, `dashboard`, `build_summary`,
`analytics`, `summary`, `summary_card`, and 3 more.

[`services/cowork_agent/adapters/claude_code/usage.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/claude_code/usage.py) · code · 16351 bytes

### visualizer_source.py

Claude Code visualizer source — tails `~/.claude/projects/*.jsonl` and reads
`~/.claude/sessions/.json` for live presence. Classes: `Source`. Functions:
`_is_duplicate_turn_event`, `_pid_alive`.

[`services/cowork_agent/adapters/claude_code/visualizer_source.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/claude_code/visualizer_source.py) · code · 21522 bytes

_Generated 2026-12-03 05:45 UTC from `main`._
