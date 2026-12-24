<!-- quirq-wiki-generated repo=chat dir=searxng -->

# chat / searxng

Source: [searxng](https://github.com/quirq-ai/chat/tree/main/searxng) in [chat](https://github.com/quirq-ai/chat).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### settings.yml

YAML file `settings.yml`. Top-level keys: `# SearXNG inside the quirq chat container`,
`use_default_settings`, `general`, `search`, `server`, `outgoing`, `engines`. SearXNG inside
the quirq chat container: the web_search tool's search engine. It listens only on 127.0.0.1,
so nothing outside the container can reach it; there is no web page for people. Everything
not set here is SearXNG's own default.

[`searxng/settings.yml`](https://github.com/quirq-ai/chat/blob/main/searxng/settings.yml) · code · 1251 bytes

_Generated 2026-12-24 12:52 UTC from `main`._
