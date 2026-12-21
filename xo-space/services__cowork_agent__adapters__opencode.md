<!-- quirq-wiki-generated repo=xo-space dir=services/cowork_agent/adapters/opencode -->

# xo-space / services/cowork_agent/adapters/opencode

Source: [services/cowork_agent/adapters/opencode](https://github.com/quirq-ai/xo-space/tree/main/services/cowork_agent/adapters/opencode) in [xo-space](https://github.com/quirq-ai/xo-space).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### __init__.py

Empty file `__init__.py` in the source tree. It is present (often as a placeholder or
`.gitkeep` stand-in) but contains no content to describe.

[`services/cowork_agent/adapters/opencode/__init__.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/opencode/__init__.py) · empty · 0 bytes

### adapter.py

Python module `adapter.py`. Classes: `Adapter`.

[`services/cowork_agent/adapters/opencode/adapter.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/opencode/adapter.py) · code · 522 bytes

### agents.py

OpenCode agents capability. Functions: `list_agents`, `create_agent`, `get_detail`, `patch`,
`delete`.

[`services/cowork_agent/adapters/opencode/agents.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/opencode/agents.py) · code · 6494 bytes

### channels_status.py

OpenCode has no messaging channels: the empty envelope. Functions: `get_channels_status`.

[`services/cowork_agent/adapters/opencode/channels_status.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/opencode/channels_status.py) · code · 267 bytes

### history.py

OpenCode's sessions, runs and transcripts, read from its own database without ever writing
to it. Functions: `connect`, `stamp`, `exists`, `sessions`, `runs`, `last_seq`, `seq_of`,
`spent`, and 4 more.

[`services/cowork_agent/adapters/opencode/history.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/opencode/history.py) · code · 9540 bytes

### local_models.py

Saved local servers as a session sees them: the provider config, which are up, which model
runs where. Functions: `provider`, `provider_id`, `owner`, `server_fixes`, `model_fixes`,
`fixes`, `fix_for`, `discovered_twin`.

[`services/cowork_agent/adapters/opencode/local_models.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/opencode/local_models.py) · code · 3705 bytes

### model_servers.py

Local model servers: find, check, try, save. Classes: `ModelServerError`. Functions:
`normalize_base_url`, `key_env`, `detect`, `listing`, `check`, `try_model`, `configured`,
`saved`, and 5 more.

[`services/cowork_agent/adapters/opencode/model_servers.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/opencode/model_servers.py) · code · 20925 bytes

### models_status.py

OpenCode's models-status view: every model its probe lists is usable, and none listed is not
a sign-out. Functions: `available_models`, `build_status_view`, `get_models_status`.

[`services/cowork_agent/adapters/opencode/models_status.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/opencode/models_status.py) · code · 2307 bytes

### oneshot_prompt.py

Capability `oneshot_prompt`: one tool-free OpenCode completion (thread summaries), isolated
from the person's setup. Classes: `OpencodeOneshot`. Functions: `build_argv`, `result`,
`oneshot`.

[`services/cowork_agent/adapters/opencode/oneshot_prompt.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/opencode/oneshot_prompt.py) · code · 8288 bytes

### providers_status.py

OpenCode's providers-status: the OpenCode account tile and one tile per saved local server.
Functions: `get_providers_status`.

[`services/cowork_agent/adapters/opencode/providers_status.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/opencode/providers_status.py) · code · 1029 bytes

### session_prompts.py

Python module `session_prompts.py`. Functions: `collect_session_prompts`.

[`services/cowork_agent/adapters/opencode/session_prompts.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/opencode/session_prompts.py) · code · 146 bytes

### sessions.py

Python module `sessions.py`. Classes: `_DbObservations`. Functions:
`enrich_project_session`, `set_session_directory`.

[`services/cowork_agent/adapters/opencode/sessions.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/opencode/sessions.py) · code · 2494 bytes

### skill_roots.py

The folders OpenCode loads skills from, `/SKILL.md` in each. Functions: `roots`.

[`services/cowork_agent/adapters/opencode/skill_roots.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/opencode/skill_roots.py) · code · 492 bytes

### turn_usage.py

Capability `turn_usage`: at boot, a turn cut by a restart gets its tokens from OpenCode's
own database. Functions: `usage_of`.

[`services/cowork_agent/adapters/opencode/turn_usage.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/opencode/turn_usage.py) · code · 1962 bytes

### visualizer_source.py

Activity feed from OpenCode's database: new parts and user messages past each session's
cursor. Classes: `Source`. Functions: `_old_cursors_file`, `_valid`.

[`services/cowork_agent/adapters/opencode/visualizer_source.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/opencode/visualizer_source.py) · code · 3529 bytes

_Generated 2026-12-21 13:41 UTC from `main`._
