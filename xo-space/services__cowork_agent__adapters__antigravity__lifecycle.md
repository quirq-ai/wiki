<!-- quirq-wiki-generated repo=xo-space dir=services/cowork_agent/adapters/antigravity/lifecycle -->

# xo-space / services/cowork_agent/adapters/antigravity/lifecycle

Source: [services/cowork_agent/adapters/antigravity/lifecycle](https://github.com/quirq-ai/xo-space/tree/main/services/cowork_agent/adapters/antigravity/lifecycle) in [xo-space](https://github.com/quirq-ai/xo-space).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### __init__.py

agy's lifecycle (the `lifecycle` capability): where its CLI is, whether it is new enough,
its login check and its sign-in. Functions: `find_binary`, `version_tuple`, `update_note`.

[`services/cowork_agent/adapters/antigravity/lifecycle/__init__.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/antigravity/lifecycle/__init__.py) · code · 2820 bytes

### login.py

Is agy signed in, and as whom: asked of agy itself, `agy login --status` (agy 1.5.28+), as
Grok Build's login is asked of `grok models`. Functions: `token_files`, `authenticated`,
`decided`, `own_login`, `api_key_login`, `logged_in`, `signed_in_email`,
`account_fingerprint`, and 1 more.

[`services/cowork_agent/adapters/antigravity/lifecycle/login.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/antigravity/lifecycle/login.py) · code · 5894 bytes

### signin.py

agy's sign-in, `agy login --no-browser (agy 1.5.28+): it prints `Open this URL in a browser
to sign in with Google:`` and a Google OAuth URL, then reads the pasted authorization code
(or the full callback URL) from stdin. Functions: `auth_url`, `code`.

[`services/cowork_agent/adapters/antigravity/lifecycle/signin.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/antigravity/lifecycle/signin.py) · code · 2000 bytes

_Generated 2026-12-23 12:48 UTC from `main`._
