<!-- quirq-wiki-generated repo=xo-space dir=routers/auth -->

# xo-space / routers/auth

Source: [routers/auth](https://github.com/quirq-ai/xo-space/tree/main/routers/auth) in [xo-space](https://github.com/quirq-ai/xo-space).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### __init__.py

Identity: Clerk-backed xo-auth (auth.py).

[`routers/auth/__init__.py`](https://github.com/quirq-ai/xo-space/blob/main/routers/auth/__init__.py) · code · 175 bytes

### auth.py

Auth router and auth-state helpers for XO Space API. Defines the `router` application
object. HTTP routes: `POST /start`, `GET /status/{auth_session_id}`, `POST /consume`, `GET
/whoami`, `GET /state`, `POST /logout`. Classes: `XOAuthStartRequest`,
`XOAuthConsumeRequest`.

[`routers/auth/auth.py`](https://github.com/quirq-ai/xo-space/blob/main/routers/auth/auth.py) · code · 8531 bytes

_Generated 2026-12-03 05:45 UTC from `main`._
