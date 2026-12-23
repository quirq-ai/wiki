<!-- quirq-wiki-generated repo=xo-space dir=services/cowork_agent/adapters/opencode/lifecycle -->

# xo-space / services/cowork_agent/adapters/opencode/lifecycle

Source: [services/cowork_agent/adapters/opencode/lifecycle](https://github.com/quirq-ai/xo-space/tree/main/services/cowork_agent/adapters/opencode/lifecycle) in [xo-space](https://github.com/quirq-ai/xo-space).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### __init__.py

OpenCode's lifecycle: where its CLI is, its login check and its device sign-in (commands are
in its manifest). Functions: `find_binary`, `landed`, `account`, `workspace`, `logged_in`,
`command`, `auth_url`.

[`services/cowork_agent/adapters/opencode/lifecycle/__init__.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/opencode/lifecycle/__init__.py) · code · 2756 bytes

### logins.py

OpenCode's saved logins, read from its own database without ever selecting the credential
value. Classes: `Login`. Functions: `db_path`, `read_only_uri`, `stamp`, `active_logins`,
`read_active`, `saved_logins`.

[`services/cowork_agent/adapters/opencode/lifecycle/logins.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/opencode/lifecycle/logins.py) · code · 2436 bytes

_Generated 2026-12-23 12:48 UTC from `main`._
