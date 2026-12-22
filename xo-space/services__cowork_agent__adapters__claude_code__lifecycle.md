<!-- quirq-wiki-generated repo=xo-space dir=services/cowork_agent/adapters/claude_code/lifecycle -->

# xo-space / services/cowork_agent/adapters/claude_code/lifecycle

Source: [services/cowork_agent/adapters/claude_code/lifecycle](https://github.com/quirq-ai/xo-space/tree/main/services/cowork_agent/adapters/claude_code/lifecycle) in [xo-space](https://github.com/quirq-ai/xo-space).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### __init__.py

claude's lifecycle (the `lifecycle` capability): where its CLI is, its login, account and
sign-in. Functions: `find_binary`.

[`services/cowork_agent/adapters/claude_code/lifecycle/__init__.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/claude_code/lifecycle/__init__.py) · code · 1747 bytes

### login.py

Is claude signed in, on which account, and by an API key: read from its own files and
today's auth function (`apply_auth`), never a vendor call. Functions: `native_login`,
`logged_in`, `account_fingerprint`, `api_key_login`, `login_identity`, `signed_in_email`.

[`services/cowork_agent/adapters/claude_code/lifecycle/login.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/claude_code/lifecycle/login.py) · code · 5219 bytes

### signin.py

claude's sign-in, `claude auth login --claudeai: it prints `If the browser didn't open,
visit: ` and reads the code#state` Claude's page shows; a wrong one prints `Invalid code…`
and it reads again. Functions: `auth_url`, `code`, `mark_onboarded`, `legacy_view`.

[`services/cowork_agent/adapters/claude_code/lifecycle/signin.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/claude_code/lifecycle/signin.py) · code · 5497 bytes

_Generated 2026-12-22 13:04 UTC from `main`._
