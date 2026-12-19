<!-- quirq-wiki-generated repo=xo-space dir=services/cowork_agent/adapters/codex/lifecycle -->

# xo-space / services/cowork_agent/adapters/codex/lifecycle

Source: [services/cowork_agent/adapters/codex/lifecycle](https://github.com/quirq-ai/xo-space/tree/main/services/cowork_agent/adapters/codex/lifecycle) in [xo-space](https://github.com/quirq-ai/xo-space).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### __init__.py

codex's lifecycle (the `lifecycle` capability): where its CLI is, its login, account, sign-
in and the credential an `openai` account listener is given. Functions: `find_binary`.

[`services/cowork_agent/adapters/codex/lifecycle/__init__.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/codex/lifecycle/__init__.py) · code · 1826 bytes

### login.py

Is codex signed in, and with what: read from `$CODEX_HOME/auth.json` only, never a vendor
call. Functions: `codex_home`, `read_auth`, `signed_in`, `identity`, `account_fingerprint`,
`api_key_login`, `logged_in`, `credential`, and 1 more.

[`services/cowork_agent/adapters/codex/lifecycle/login.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/codex/lifecycle/login.py) · code · 6191 bytes

### signin.py

codex's sign-in, `codex login --device-auth`: it prints a link and a one-time code, and
waits until the person has entered it. Functions: `auth_url`, `legacy_view`.

[`services/cowork_agent/adapters/codex/lifecycle/signin.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/codex/lifecycle/signin.py) · code · 1678 bytes

_Generated 2026-12-19 11:08 UTC from `main`._
