<!-- quirq-wiki-generated repo=xo-space dir=utils -->

# xo-space / utils

Source: [utils](https://github.com/quirq-ai/xo-space/tree/main/utils) in [xo-space](https://github.com/quirq-ai/xo-space).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### __init__.py

Shared utility helpers for the xo-space project.

[`utils/__init__.py`](https://github.com/quirq-ai/xo-space/blob/main/utils/__init__.py) · code · 55 bytes

### local_port.py

Deterministic port selection for local server startup. Classes:
`LocalPortsUnavailableError`. Functions: `is_port_available`, `resolve_server_port`.

[`utils/local_port.py`](https://github.com/quirq-ai/xo-space/blob/main/utils/local_port.py) · code · 2091 bytes

### runtime_env.py

Environment-derived runtime facts that are needed below the services layer. Functions:
`quirq_state_dir`, `logs_dir`, `inbox_activity_dir`, `scheduler_dir`,
`watcher_tick_interval_seconds`.

[`utils/runtime_env.py`](https://github.com/quirq-ai/xo-space/blob/main/utils/runtime_env.py) · code · 2458 bytes

### safe_read.py

Reading a state file whole without trusting what sits at its path. Classes:
`NotARegularFile`, `FileTooLarge`. Functions: `read_text_guarded`.

[`utils/safe_read.py`](https://github.com/quirq-ai/xo-space/blob/main/utils/safe_read.py) · code · 2895 bytes

### schedule_rule.py

When a job runs, as a calendar rule in a named time zone (standard library only). Functions:
`well_formed`, `zone`, `zone_or_utc`, `validate`, `next_after`, `upcoming`, `describe`,
`interval`.

[`utils/schedule_rule.py`](https://github.com/quirq-ai/xo-space/blob/main/utils/schedule_rule.py) · code · 8271 bytes

### stamped_output.py

Each line the server writes to its log starts with the UTC time it was written, whoever
wrote it: `print`, logging, uvicorn, a traceback. Classes: `StampedLines`. Functions:
`stamp_lines`.

[`utils/stamped_output.py`](https://github.com/quirq-ai/xo-space/blob/main/utils/stamped_output.py) · code · 1856 bytes

_Generated 2026-12-09 19:32 UTC from `main`._
