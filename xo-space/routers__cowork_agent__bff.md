<!-- quirq-wiki-generated repo=xo-space dir=routers/cowork_agent/bff -->

# xo-space / routers/cowork_agent/bff

Source: [routers/cowork_agent/bff](https://github.com/quirq-ai/xo-space/tree/main/routers/cowork_agent/bff) in [xo-space](https://github.com/quirq-ai/xo-space).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### __init__.py

BFF (Backend-for-Frontend) layer.

[`routers/cowork_agent/bff/__init__.py`](https://github.com/quirq-ai/xo-space/blob/main/routers/cowork_agent/bff/__init__.py) · code · 1542 bytes

### _native_usage_views.py

On-demand project and Space presentation for runtimes with native usage views. Functions:
`date_from_ms`, `rolling_key_for`, `provider_for_model`, `row_total_tokens`,
`by_day_from_stats`, `tokens_from_stats`, `model_call_counts_from_by_day`,
`model_usage_entries`, and 13 more.

[`routers/cowork_agent/bff/_native_usage_views.py`](https://github.com/quirq-ai/xo-space/blob/main/routers/cowork_agent/bff/_native_usage_views.py) · code · 23349 bytes

### _usage_views.py

Project and Space usage from stored telemetry and native adapter observations. Classes:
`Scope`. Functions: `summary_card`, `analytics`, `sessions`, `summary`, `one_session`,
`dashboard`.

[`routers/cowork_agent/bff/_usage_views.py`](https://github.com/quirq-ai/xo-space/blob/main/routers/cowork_agent/bff/_usage_views.py) · code · 10904 bytes

### _visualizer_models.py

Pydantic response models for the visualizer BFF endpoints. Classes: `_ForbidExtra`,
`AnalyticsStats`, `CostAndTokensEntry`, `MessagesEntry`, `PerformanceEntry`,
`ToolUsageEntry`, `ToolUsage`, `ModelUsageEntry`, and 45 more.

[`routers/cowork_agent/bff/_visualizer_models.py`](https://github.com/quirq-ai/xo-space/blob/main/routers/cowork_agent/bff/_visualizer_models.py) · code · 21584 bytes

### _visualizer_presenter.py

Shared presentation helpers for the visualizer BFF routers (project and workspace scope):
query errors, the UTC day list, and the timeline's event types. Functions: `bad_query`,
`check_dates`, `zero_filled_dates`, `parse_types_param`.

[`routers/cowork_agent/bff/_visualizer_presenter.py`](https://github.com/quirq-ai/xo-space/blob/main/routers/cowork_agent/bff/_visualizer_presenter.py) · code · 2864 bytes

### connections.py

BFF routes for polled connections (the Inbox's Connections section and the Connectors tab's
Polling drawer). Defines the `router` application object. HTTP routes: `GET
/api/connections`, `GET /api/connections/{toolkit}`, `PUT /api/connections/{toolkit}`,
`DELETE /api/connections/{toolkit}`, `POST /api/connections/{toolkit}/poll`, `POST
/api/connections/{toolkit}/account`, and 1 more. Classes: `ConfigureBody`.

[`routers/cowork_agent/bff/connections.py`](https://github.com/quirq-ai/xo-space/blob/main/routers/cowork_agent/bff/connections.py) · code · 4186 bytes

### deploy.py

Deploying a project to XO Launchpad: the Deploy panel's routes. Defines the `router`
application object. HTTP routes: `GET /api/deploy/flow`, `GET /api/deploy/sizes`, `GET
/api/deploy/{project}/check`, `GET /api/deploy/{project}/preflight`, `POST
/api/deploy/{project}`, `DELETE /api/deploy/{project}`, and 5 more. Classes:
`DeployRequest`, `LinkRequest`, `AgentRequest`.

[`routers/cowork_agent/bff/deploy.py`](https://github.com/quirq-ai/xo-space/blob/main/routers/cowork_agent/bff/deploy.py) · code · 10496 bytes

### errors.py

HTTP glue for Space BFF routes: ServiceError to HTTPException/response, and ForbidExtra
(unknown key = 422). Classes: `ForbidExtra`. Functions: `http_error`, `refused_response`.

[`routers/cowork_agent/bff/errors.py`](https://github.com/quirq-ai/xo-space/blob/main/routers/cowork_agent/bff/errors.py) · code · 1011 bytes

### fields.py

Request fields the BFF routes share.

[`routers/cowork_agent/bff/fields.py`](https://github.com/quirq-ai/xo-space/blob/main/routers/cowork_agent/bff/fields.py) · code · 451 bytes

### filters.py

Visibility and validation predicates for the BFF layer. Functions: `is_valid_key`,
`is_valid_value`, `is_hidden_key`, `preview_value`, `is_temp_name`, `is_hidden_name`,
`is_root_only_hidden`, `is_valid_workspace_id`.

[`routers/cowork_agent/bff/filters.py`](https://github.com/quirq-ai/xo-space/blob/main/routers/cowork_agent/bff/filters.py) · code · 4276 bytes

### inbox.py

BFF routes for the Space inbox. Defines the `router` application object. HTTP routes: `GET
/api/inbox`, `POST /api/inbox`, `PATCH /api/inbox`, `PATCH /api/inbox/{item_id}`, `DELETE
/api/inbox/{item_id}`. Classes: `CreateItemBody`, `UpdateItemBody`, `UpdateManyBody`.
Functions: `list_inbox`, `create_inbox_item`, `update_inbox_items`, `update_inbox_item`,
`delete_inbox_item`. Built with FastAPI.

[`routers/cowork_agent/bff/inbox.py`](https://github.com/quirq-ai/xo-space/blob/main/routers/cowork_agent/bff/inbox.py) · code · 3542 bytes

### project_clones.py

Clone jobs started by `POST /api/xo-projects with "wait": false`. Defines the `router`
application object. HTTP routes: `GET /api/xo-projects/clones/{clone_id}`, `DELETE /api/xo-
projects/clones/{clone_id}`. Functions: `clone_status`, `cancel_clone`.

[`routers/cowork_agent/bff/project_clones.py`](https://github.com/quirq-ai/xo-space/blob/main/routers/cowork_agent/bff/project_clones.py) · code · 1529 bytes

### project_management.py

Local project management. All filesystem and sharing policy is in services. Defines the
`router` application object. HTTP routes: `POST /api/xo-projects`, `GET /api/xo-
projects/{project_id}/removal`, `DELETE /api/xo-projects/{project_id}`. Classes:
`CloneProject`, `RemoveProject`. Functions: `clone_error`, `clone_project`,
`removal_status`, `remove_project`.

[`routers/cowork_agent/bff/project_management.py`](https://github.com/quirq-ai/xo-space/blob/main/routers/cowork_agent/bff/project_management.py) · code · 3583 bytes

### project_sharing.py

BFF routes for the commit relay — the Space UI's only relay surface. Defines the `router`
application object. HTTP routes: `GET /api/project-sharing/status`, `POST /api/project-
sharing/check`, `POST /api/xo-projects/{project_id}/apply`, `GET /api/xo-
projects/{project_id}/commits`, `GET /api/xo-projects/{project_id}/members`, `POST /api/xo-
projects/{project_id}/share`, and 1 more. Classes: `ShareBody`.

[`routers/cowork_agent/bff/project_sharing.py`](https://github.com/quirq-ai/xo-space/blob/main/routers/cowork_agent/bff/project_sharing.py) · code · 3223 bytes

### read_host.py

The Host check on the routes that answer with a project's files. Functions:
`require_read_host`. Built with FastAPI.

[`routers/cowork_agent/bff/read_host.py`](https://github.com/quirq-ai/xo-space/blob/main/routers/cowork_agent/bff/read_host.py) · code · 879 bytes

### secrets.py

BFF secrets routes — read & edit with curated shape. Defines the `router` application
object. HTTP routes: `GET /api/secrets`, `GET /api/secrets/{key}/reveal`, `PUT
/api/secrets`, `PATCH /api/secrets/{key}`, `DELETE /api/secrets/{key}`. Classes:
`SecretSummary`, `ListSecretsResponse`, `RevealResponse`, `SecretItem`, `PutSecretsRequest`,
`PatchSecretRequest`, `DeleteSecretResponse`.

[`routers/cowork_agent/bff/secrets.py`](https://github.com/quirq-ai/xo-space/blob/main/routers/cowork_agent/bff/secrets.py) · code · 6901 bytes

### ui_writer.py

UI writer key check: the proxy adds the header only to requests that carry its page's Origin
and Sec-Fetch-Site. Functions: `check_ui_writer`, `require_ui_writer`.

[`routers/cowork_agent/bff/ui_writer.py`](https://github.com/quirq-ai/xo-space/blob/main/routers/cowork_agent/bff/ui_writer.py) · code · 854 bytes

### visualizer.py

Project-scope BFF endpoints over one project's state. Defines the `router` application
object.

[`routers/cowork_agent/bff/visualizer.py`](https://github.com/quirq-ai/xo-space/blob/main/routers/cowork_agent/bff/visualizer.py) · code · 54348 bytes

### workspace_visualizer.py

Workspace-scope BFF endpoints over `/.xo/`. Defines the `router` application object. HTTP
routes: `GET /api/xo-projects/usage`, `GET /api/xo-projects/usage/summary/card`, `GET
/api/xo-projects/usage/analytics`, `GET /api/xo-projects/usage/sessions`, `GET /api/xo-
projects/usage/summary`, `GET /api/xo-projects/usage/sessions/{session_id}`, and 3 more.
Classes: `WorkspaceWorkitem`, `SkippedProject`, `WorkspaceWorkitemsResponse`.

[`routers/cowork_agent/bff/workspace_visualizer.py`](https://github.com/quirq-ai/xo-space/blob/main/routers/cowork_agent/bff/workspace_visualizer.py) · code · 15449 bytes

### xo_project_files.py

Project file routes (save, changes, edits, undo, versions, file ops); every write needs the
UI writer key. Defines the `router` application object.

[`routers/cowork_agent/bff/xo_project_files.py`](https://github.com/quirq-ai/xo-space/blob/main/routers/cowork_agent/bff/xo_project_files.py) · code · 9564 bytes

### xo_projects.py

GET /api/xo-projects — BFF list of user projects. Defines the `router` application object.
HTTP routes: `GET /api/xo-projects`, `GET /api/xo-projects/{project_id}/tree`, `GET /api/xo-
projects/{project_id}/file`, `GET /api/xo-projects/{project_id}/image`, `GET /api/xo-
projects/{project_id}/download`, `GET /api/xo-projects/{project_id}/file-history`.

[`routers/cowork_agent/bff/xo_projects.py`](https://github.com/quirq-ai/xo-space/blob/main/routers/cowork_agent/bff/xo_projects.py) · code · 26016 bytes

_Generated 2026-12-24 12:54 UTC from `main`._
