<!-- quirq-wiki-generated repo=xo-space dir=services/cowork_agent/registry -->

# xo-space / services/cowork_agent/registry

Source: [services/cowork_agent/registry](https://github.com/quirq-ai/xo-space/tree/main/services/cowork_agent/registry) in [xo-space](https://github.com/quirq-ai/xo-space).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### __init__.py

The agent framework: discovery, configuration, and dispatch wiring.

[`services/cowork_agent/registry/__init__.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/registry/__init__.py) · code · 486 bytes

### adapter_registry.py

Adapter resolution — no hardcoded agent list. Functions: `get_adapter`, `list_adapters`.

[`services/cowork_agent/registry/adapter_registry.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/registry/adapter_registry.py) · code · 1812 bytes

### agent_env.py

Helpers for the active agent's `.env` file. Functions: `parse_env_file`,
`serialize_env_file`, `load_env_entries`, `save_env_entries`, `upsert_env_entry`.

[`services/cowork_agent/registry/agent_env.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/registry/agent_env.py) · code · 6632 bytes

### agent_registry.py

Agent manifest registry. Classes: `AgentManifest`, `UnknownRuntime`. Functions:
`preferred_runtime`, `set_preferred_runtime`, `runtimes`, `runtime`, `installed`,
`installed_runtimes`, `default_runtime`, `resolve_runtime`, and 6 more.

[`services/cowork_agent/registry/agent_registry.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/registry/agent_registry.py) · code · 12632 bytes

### agent_settings.py

Helpers for the active agent's JSON `config_file` (e.g. Functions: `merge_settings_env`,
`clear_settings_env`, `read_settings_env`.

[`services/cowork_agent/registry/agent_settings.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/registry/agent_settings.py) · code · 3989 bytes

### settings.py

Environment, paths, and constants for the cowork_agent subsystem. Functions:
`load_agent_config`.

[`services/cowork_agent/registry/settings.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/registry/settings.py) · code · 3267 bytes

_Generated 2026-11-30 17:33 UTC from `main`._
