<!-- quirq-wiki-generated repo=xo-space dir=routers/cowork_agent/coworker -->

# xo-space / routers/cowork_agent/coworker

Source: [routers/cowork_agent/coworker](https://github.com/quirq-ai/xo-space/tree/main/routers/cowork_agent/coworker) in [xo-space](https://github.com/quirq-ai/xo-space).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### __init__.py

Routes of the coworker add-ons (`services/coworker`): views that exist only for the xo-
coworker UI, under `/api/coworker/`, kept apart from Space's core routes so the core stays
small.

[`routers/cowork_agent/coworker/__init__.py`](https://github.com/quirq-ai/xo-space/blob/main/routers/cowork_agent/coworker/__init__.py) · code · 643 bytes

### finder.py

Coworker-only routes listing every path of a root (/paths) and searching its lines
(/search). Defines the `router` application object. HTTP routes: `GET /api/coworker/xo-
projects/{project_id}/paths`, `GET /api/coworker/xo-projects/{project_id}/search`.
Functions: `project_paths`, `project_search`.

[`routers/cowork_agent/coworker/finder.py`](https://github.com/quirq-ai/xo-space/blob/main/routers/cowork_agent/coworker/finder.py) · code · 2160 bytes

### github.py

The coworker's Issues & PRs page: a project's pull requests, and one issue or pull request
as a person opens it. Defines the `router` application object. HTTP routes: `GET /api/xo-
projects/{project_id}/github/pulls`, `GET /api/xo-
projects/{project_id}/github/issues/{number}`, `GET /api/xo-
projects/{project_id}/github/pulls/{number}`.

[`routers/cowork_agent/coworker/github.py`](https://github.com/quirq-ai/xo-space/blob/main/routers/cowork_agent/coworker/github.py) · code · 2078 bytes

### updates.py

Settings > Updates (`services/coworker/updates`): check the installed xo-space and xo-
coworker against a branch, update both, and follow the update. Defines the `router`
application object. HTTP routes: `GET /api/coworker/updates/status`, `POST
/api/coworker/updates/apply`, `GET /api/coworker/updates/runs/latest`. Classes: `ApplyBody`.
Functions: `update_status`, `update_apply`, `update_latest_run`.

[`routers/cowork_agent/coworker/updates.py`](https://github.com/quirq-ai/xo-space/blob/main/routers/cowork_agent/coworker/updates.py) · code · 2707 bytes

### versions.py

GET /api/coworker/xo-projects/{project_id}/version: one project file's bytes at a commit
(`services/coworker/versions`). Defines the `router` application object. HTTP routes: `GET
/api/coworker/xo-projects/{project_id}/version`. Functions: `file_version`.

[`routers/cowork_agent/coworker/versions.py`](https://github.com/quirq-ai/xo-space/blob/main/routers/cowork_agent/coworker/versions.py) · code · 4873 bytes

_Generated 2026-12-05 14:47 UTC from `main`._
