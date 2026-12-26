<!-- quirq-wiki-generated repo=xo-space dir=services/cowork_agent/adapters/grok_build/lifecycle -->

# xo-space / services/cowork_agent/adapters/grok_build/lifecycle

Source: [services/cowork_agent/adapters/grok_build/lifecycle](https://github.com/quirq-ai/xo-space/tree/main/services/cowork_agent/adapters/grok_build/lifecycle) in [xo-space](https://github.com/quirq-ai/xo-space).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### __init__.py

grok's lifecycle (the `lifecycle` capability): where its CLI is, its login check and its
sign-in. Functions: `find_binary`, `authenticated`, `decided`, `login_files`,
`login_fingerprint`, `own_login`, `signed_in_email`, `auth_url`.

[`services/cowork_agent/adapters/grok_build/lifecycle/__init__.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/grok_build/lifecycle/__init__.py) · code · 6334 bytes

### sign_out.py

XO sign-out removes only the grants this adapter installed. Runnable as a script via `if
__name__ == '__main__'`. Functions: `main`.

[`services/cowork_agent/adapters/grok_build/lifecycle/sign_out.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/grok_build/lifecycle/sign_out.py) · code · 580 bytes

_Generated 2026-12-26 12:01 UTC from `main`._
