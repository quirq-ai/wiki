<!-- quirq-wiki-generated repo=xo-space dir=services/telemetry -->

# xo-space / services/telemetry

Source: [services/telemetry](https://github.com/quirq-ai/xo-space/tree/main/services/telemetry) in [xo-space](https://github.com/quirq-ai/xo-space).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### __init__.py

The usage service: every runtime's usage, read once into telemetry.db, for every view.
Classes: `Service`. Functions: `live`, `failed_files`, `db_path`, `disabled`, `service`,
`usage`, `runtime_views`, `project_sessions`, and 2 more.

[`services/telemetry/__init__.py`](https://github.com/quirq-ai/xo-space/blob/main/services/telemetry/__init__.py) · code · 9557 bytes

### argus_import.py

The switch-over from Argus: its history, imported once. Functions: `argus_path`,
`import_once`.

[`services/telemetry/argus_import.py`](https://github.com/quirq-ai/xo-space/blob/main/services/telemetry/argus_import.py) · code · 7100 bytes

### combine.py

Every runtime's usage as one answer, for every usage view. Classes: `Usage`. Functions:
`merge_dashboards`, `merge_sync`, `add_card`, `add_analytics`, `add_sessions`,
`add_summary`.

[`services/telemetry/combine.py`](https://github.com/quirq-ai/xo-space/blob/main/services/telemetry/combine.py) · code · 27927 bytes

### ingest.py

Reading what changed: every runtime's files, through its own reader, into the store.
Classes: `Reader`.

[`services/telemetry/ingest.py`](https://github.com/quirq-ai/xo-space/blob/main/services/telemetry/ingest.py) · code · 11135 bytes

### pricing.py

Standard token price estimates. Each adapter supplies its model ID and token counts.
Classes: `PriceTable`. Functions: `table`, `reload_rates`, `failures`, `estimate`.

[`services/telemetry/pricing.py`](https://github.com/quirq-ai/xo-space/blob/main/services/telemetry/pricing.py) · code · 3161 bytes

### project_events.py

Read-time rollups of native adapter events for project and Space usage views. Functions:
`session_stats`, `retained`, `retain`, `rollup`.

[`services/telemetry/project_events.py`](https://github.com/quirq-ai/xo-space/blob/main/services/telemetry/project_events.py) · code · 11842 bytes

### query.py

Every usage view of the stored runtimes, read from the totals `Store.derive` keeps. Classes:
`Window`, `Totals`. Functions: `session_history`.

[`services/telemetry/query.py`](https://github.com/quirq-ai/xo-space/blob/main/services/telemetry/query.py) · code · 30327 bytes

### records.py

What a runtime's reader hands the usage service: the same five records for every runtime.
Classes: `Session`, `Prompt`, `Call`, `Tool`, `ToolResult`. Functions: `micros`, `check`.

[`services/telemetry/records.py`](https://github.com/quirq-ai/xo-space/blob/main/services/telemetry/records.py) · code · 4772 bytes

### runtimes.py

The runtimes the usage service reads, found through the adapter loader. Classes: `Runtime`.
Functions: `file_stamp`, `runtimes`, `runtime`.

[`services/telemetry/runtimes.py`](https://github.com/quirq-ai/xo-space/blob/main/services/telemetry/runtimes.py) · code · 7522 bytes

### sessions_view.py

The Sessions view's share of one runtime the service reads, from the day totals. Classes:
`_Totals`. Functions: `contribution`.

[`services/telemetry/sessions_view.py`](https://github.com/quirq-ai/xo-space/blob/main/services/telemetry/sessions_view.py) · code · 8298 bytes

### store.py

telemetry.db: every runtime's usage records, kept once, with the day totals the views read.
Classes: `_CorruptStore`, `Store`. Functions: `zone_of`.

[`services/telemetry/store.py`](https://github.com/quirq-ai/xo-space/blob/main/services/telemetry/store.py) · code · 26882 bytes

_Generated 2026-12-23 12:48 UTC from `main`._
