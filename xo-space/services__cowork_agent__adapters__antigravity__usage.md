<!-- quirq-wiki-generated repo=xo-space dir=services/cowork_agent/adapters/antigravity/usage -->

# xo-space / services/cowork_agent/adapters/antigravity/usage

Source: [services/cowork_agent/adapters/antigravity/usage](https://github.com/quirq-ai/xo-space/tree/main/services/cowork_agent/adapters/antigravity/usage) in [xo-space](https://github.com/quirq-ai/xo-space).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### __init__.py

Public usage capability for antigravity.

[`services/cowork_agent/adapters/antigravity/usage/__init__.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/antigravity/usage/__init__.py) · code · 181 bytes

### reader.py

Antigravity (agy)'s usage: where it lives and how it counts. Functions: `discover`, `stamp`,
`read_whole`, `price`.

[`services/cowork_agent/adapters/antigravity/usage/reader.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/antigravity/usage/reader.py) · code · 9587 bytes

### tokens.py

Antigravity (agy) token accounting: agy's own per-call usage records, read from its SQLite
trajectory store. Classes: `Call`, `Conversation`. Functions: `store_stamp`,
`read_conversation`.

[`services/cowork_agent/adapters/antigravity/usage/tokens.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/adapters/antigravity/usage/tokens.py) · code · 10621 bytes

_Generated 2026-12-09 19:32 UTC from `main`._
