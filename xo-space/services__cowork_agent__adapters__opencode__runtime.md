<!-- quirq-wiki-generated repo=xo-space dir=services/cowork_agent/adapters/opencode/runtime -->

# xo-space / services/cowork_agent/adapters/opencode/runtime

Source: [services/cowork_agent/adapters/opencode/runtime](https://github.com/quirq-ai/xo-space/tree/main/services/cowork_agent/adapters/opencode/runtime) in [xo-space](https://github.com/quirq-ai/xo-space).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### __init__.py

OpenCode over ACP (opencode acp), with XO's plugin and gate in front of its tool calls.
Classes: `OpencodeRuntime`. Functions: `config_fingerprint`, `role_file`, `runtime`.

[`services/cowork_agent/adapters/opencode/runtime/__init__.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/opencode/runtime/__init__.py) · code · 11425 bytes

### config.py

The per-session OpenCode config: plugin, rules, MCP servers, instructions. Functions:
`role_text`, `global_files`, `permission_rules`, `session_config`, `write_config`,
`standalone_config`, `standalone_env`.

[`services/cowork_agent/adapters/opencode/runtime/config.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/opencode/runtime/config.py) · code · 6826 bytes

### env.py

The environment of one OpenCode session. Functions: `provider_list`, `provider_env`,
`known_env`, `server_token`, `stdio_secret`, `secret_env`, `config_location`, `session_env`.

[`services/cowork_agent/adapters/opencode/runtime/env.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/opencode/runtime/env.py) · code · 3603 bytes

### gate.py

The unix-socket gate OpenCode's XO plugin connects back to; messages are JSON lines with an
"op". Classes: `OpencodeGate`. Functions: `_servers`, `_verdict`.

[`services/cowork_agent/adapters/opencode/runtime/gate.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/opencode/runtime/gate.py) · code · 6106 bytes

### limits.py

OpenCode's plan usage, read with no model call: the Console's Go allowance and budgets from
OpenCode's own API. Functions: `snapshot`, `read`.

[`services/cowork_agent/adapters/opencode/runtime/limits.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/opencode/runtime/limits.py) · code · 3990 bytes

### probe.py

OpenCode's model list: a short-lived ACP session with no plugin and no prompt, deleted
again. Functions: `option`, `effort_options`, `models`.

[`services/cowork_agent/adapters/opencode/runtime/probe.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/opencode/runtime/probe.py) · code · 5490 bytes

### session.py

OpenCode over ACP: the gate's calls decided here, and its permission requests answered by
mode. Classes: `_Run`, `_Injected`, `_Wire`, `OpencodeSession`. Functions: `api_failure`,
`retry_notice`, `acp_usage`, `elicit`, `steer`.

[`services/cowork_agent/adapters/opencode/runtime/session.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/opencode/runtime/session.py) · code · 30157 bytes

### support.py

What OpenCode supports beyond the ACP base: its own spec fields, its feature list and its
minimum version. Functions: `require_version`, `check`, `features`.

[`services/cowork_agent/adapters/opencode/runtime/support.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/opencode/runtime/support.py) · code · 4546 bytes

### tools.py

OpenCode's tool calls (the gate's evaluate messages) as XO's permission requests. Functions:
`mcp_of`, `kind_of`, `own_deny`, `denied_by`, `first`, `target`, `request`.

[`services/cowork_agent/adapters/opencode/runtime/tools.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/opencode/runtime/tools.py) · code · 5654 bytes

_Generated 2026-12-24 12:54 UTC from `main`._
