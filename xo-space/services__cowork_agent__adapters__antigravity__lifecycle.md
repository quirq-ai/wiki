<!-- quirq-wiki-generated repo=xo-space dir=services/cowork_agent/adapters/antigravity/lifecycle -->

# xo-space / services/cowork_agent/adapters/antigravity/lifecycle

Source: [services/cowork_agent/adapters/antigravity/lifecycle](https://github.com/quirq-ai/xo-space/tree/main/services/cowork_agent/adapters/antigravity/lifecycle) in [xo-space](https://github.com/quirq-ai/xo-space).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### __init__.py

agy's lifecycle (the `lifecycle` capability): where its CLI is, whether it is new enough,
its login check and its sign-in. Functions: `find_binary`, `version_tuple`, `update_note`.

[`services/cowork_agent/adapters/antigravity/lifecycle/__init__.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/antigravity/lifecycle/__init__.py) · code · 2636 bytes

### login.py

Is agy signed in, and as whom: read from agy's own token file and key variables only, never
a vendor call (storm ch 04 §10). Functions: `token_file`, `login_fingerprint`,
`account_fingerprint`, `signed_in_email`, `api_key_login`, `logged_in`, `own_login`.

[`services/cowork_agent/adapters/antigravity/lifecycle/login.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/antigravity/lifecycle/login.py) · code · 5555 bytes

### signin.py

agy's sign-in, `agy acp --login: logged out, it prints `Open this link in a browser to log
in with Google:`` and a Google OAuth URL, then reads the pasted authorization code (or the
landing page's full URL) from stdin. Functions: `auth_url`, `code`.

[`services/cowork_agent/adapters/antigravity/lifecycle/signin.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/antigravity/lifecycle/signin.py) · code · 1997 bytes

_Generated 2026-12-19 11:08 UTC from `main`._
