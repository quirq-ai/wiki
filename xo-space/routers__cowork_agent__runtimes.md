<!-- quirq-wiki-generated repo=xo-space dir=routers/cowork_agent/runtimes -->

# xo-space / routers/cowork_agent/runtimes

Source: [routers/cowork_agent/runtimes](https://github.com/quirq-ai/xo-space/tree/main/routers/cowork_agent/runtimes) in [xo-space](https://github.com/quirq-ai/xo-space).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### __init__.py

Routes for the Space's runtimes as people manage them (their lifecycle).

[`routers/cowork_agent/runtimes/__init__.py`](https://github.com/quirq-ai/xo-space/blob/main/routers/cowork_agent/runtimes/__init__.py) · code · 79 bytes

### lifecycle.py

A runtime's lifecycle; the engine is `services/runtime_lifecycle`. Defines the `router`
application object. HTTP routes: `GET /api/chat/runtimes/{name}/lifecycle`, `POST
/api/chat/runtimes/{name}/sign-in`, `POST /api/chat/runtimes/{name}/sign-in/callback`,
`DELETE /api/chat/runtimes/{name}/sign-in`, `GET /api/chat/runtimes/{name}/jobs/{job_id}`.
Classes: `ActionBody`.

[`routers/cowork_agent/runtimes/lifecycle.py`](https://github.com/quirq-ai/xo-space/blob/main/routers/cowork_agent/runtimes/lifecycle.py) · code · 3589 bytes

### model_servers.py

A runtime's local model servers, from its optional `model_servers` capability. Defines the
`router` application object. Classes: `_NoEcho`, `Address`, `Try`, `Save`. Functions:
`list_servers`, `check`, `try_model`, `save`, `remove`.

[`routers/cowork_agent/runtimes/model_servers.py`](https://github.com/quirq-ai/xo-space/blob/main/routers/cowork_agent/runtimes/model_servers.py) · code · 3358 bytes

_Generated 2026-12-18 11:43 UTC from `main`._
