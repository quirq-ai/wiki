<!-- quirq-wiki-generated repo=xo-space dir=services/cowork_agent/storm/comms -->

# xo-space / services/cowork_agent/storm/comms

Source: [services/cowork_agent/storm/comms](https://github.com/quirq-ai/xo-space/tree/main/services/cowork_agent/storm/comms) in [xo-space](https://github.com/quirq-ai/xo-space).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### __init__.py

`xo_comms`: the MCP server every storm session talks through, served by xo-space itself at
`POST /mcp/space-comms` (design ch 12).

[`services/cowork_agent/storm/comms/__init__.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/storm/comms/__init__.py) · code · 526 bytes

### args.py

Reading a tool call's arguments: each check refuses with one plain sentence the agent can
act on (ch 12 §7). Functions: `text`, `effort`, `ids`, `flag`, `choice`, `limit`.

[`services/cowork_agent/storm/comms/args.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/storm/comms/args.py) · code · 2846 bytes

### calls.py

Who is calling, and running one tool call (design ch 12 §1, §2.2, §7). Classes:
`CommsError`, `TokenRefused`, `CitationRefused`, `Caller`, `ToolCall`. Functions: `resolve`,
`caller_of`, `tool_list`, `call`, `current_turn`.

[`services/cowork_agent/storm/comms/calls.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/storm/comms/calls.py) · code · 13778 bytes

### catalog_tools.py

List thread runtimes and fetch the selected runtime's model options on demand. Functions:
`list_models`.

[`services/cowork_agent/storm/comms/catalog_tools.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/storm/comms/catalog_tools.py) · code · 1500 bytes

### handlers.py

Every `xo_comms` tool's handler, by name (the tools' table is `tools.py; which role has
which is tools.ROLE_TOOLS`).

[`services/cowork_agent/storm/comms/handlers.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/storm/comms/handlers.py) · code · 2562 bytes

### jobs.py

The job tools, for every role (design ch 12 §5.8; ch 11 §14.6; §0.107). Functions:
`create_job`, `list_jobs`, `cancel_job`.

[`services/cowork_agent/storm/comms/jobs.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/storm/comms/jobs.py) · code · 10823 bytes

### owner.py

The tools that reach the person (design ch 12 §5.2–§5.5): asks, the coordinators' view of
the review queue, and proposing a project. Functions: `ask`, `withdraw_ask`, `list_review`,
`annotate_review`, `propose_project`.

[`services/cowork_agent/storm/comms/owner.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/storm/comms/owner.py) · code · 14219 bytes

### personas.py

The agent tools, for every role, as every role has the job tools. Functions:
`create_persona`, `list_personas`, `save_allowed`.

[`services/cowork_agent/storm/comms/personas.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/storm/comms/personas.py) · code · 8328 bytes

### runtimes.py

`manage_runtime`, a project coordinator's tool: install, update or uninstall a runtime's CLI
through the lifecycle engine, the same job the owner's buttons run, with the command fixed
in the runtime's manifest. Functions: `manage_runtime`, `approved`.

[`services/cowork_agent/storm/comms/runtimes.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/storm/comms/runtimes.py) · code · 4593 bytes

### talk.py

The tools agents speak, route and read with (design ch 12 §3–§5, §5.9; the PoC's `comms.py
and workspace.py`). Functions: `answered`, `round_view`, `post_message`, `reply`,
`update_status`, `react`, `no_reply_needed`, `no_such_project`, and 19 more.

[`services/cowork_agent/storm/comms/talk.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/storm/comms/talk.py) · code · 59677 bytes

### timers.py

The timer and lease tools, for threads and coordinators (w5-w7-design W6; record design v2
§4, §5 rules 5, 6 and 9). Functions: `wake_me`, `cancel_wake`, `lease`, `release`, `mine`.

[`services/cowork_agent/storm/comms/timers.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/storm/comms/timers.py) · code · 11524 bytes

### tools.py

The `xo_comms` tools: each one's schema and kind, and which roles have it (design ch 12
§3–§5, §0.54). Functions: `kind`, `unknown_tool`, `terminal_tools`, `tools_for`,
`endpoint_url`, `server_for`.

[`services/cowork_agent/storm/comms/tools.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/storm/comms/tools.py) · code · 40211 bytes

### work.py

The tools for a session's own work (design ch 12 §5.6, §5.7; ch 11 §8; w5-w7-design W5):
chat memory, the project's todos, sharing files, the records of its work and reading its
state. Functions: `read_memory`, `update_memory`, `add_todo`, `update_todo`, `list_todos`,
`share_files`, `report`, `submit_result`, and 3 more.

[`services/cowork_agent/storm/comms/work.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/storm/comms/work.py) · code · 32052 bytes

### workspace.py

The workspace coordinator's hand in every project (the owner's choice of 12-18: it runs the
Space, directing the work in every project itself). Classes: `_InProject`. Functions:
`wrap`, `in_project`.

[`services/cowork_agent/storm/comms/workspace.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/storm/comms/workspace.py) · code · 10864 bytes

_Generated 2026-12-26 12:01 UTC from `main`._
