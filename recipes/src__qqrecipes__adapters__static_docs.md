<!-- quirq-wiki-generated repo=recipes dir=src/qqrecipes/adapters/static_docs -->

# recipes / src/qqrecipes/adapters/static_docs

Source: [src/qqrecipes/adapters/static_docs](https://github.com/quirq-ai/recipes/tree/main/src/qqrecipes/adapters/static_docs) in [recipes](https://github.com/quirq-ai/recipes).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### __init__.py

static-docs: a docs-only repo, a static site or a folder of Markdown (V1-REC-02). Classes:
`StaticDocs`. Functions: `_relative`.

[`src/qqrecipes/adapters/static_docs/__init__.py`](https://github.com/quirq-ai/recipes/blob/main/src/qqrecipes/adapters/static_docs/__init__.py) · code · 7332 bytes

### qq_linkcheck.mjs

Link check for a static site or a folder of Markdown (static-docs, V1-REC-02). node
qq_linkcheck.mjs SITE_DIR JUNIT_PATH [BASE] [PAGES] Every link inside the site must resolve
to a file in SITE_DIR.

[`src/qqrecipes/adapters/static_docs/qq_linkcheck.mjs`](https://github.com/quirq-ai/recipes/blob/main/src/qqrecipes/adapters/static_docs/qq_linkcheck.mjs) · code · 6865 bytes

### qq_serve.mjs

Serve a built static site on 127.0.0.1 for deploy and run (static-docs, V1-REC-02). node
qq_serve.mjs SITE_DIR PORT [BASE] GET and HEAD only, on 127.0.0.1 only. A request path
resolves as qq_linkcheck.mjs resolves a link: the file, then PATH/index.html, PATH.html,
PATH.md.

[`src/qqrecipes/adapters/static_docs/qq_serve.mjs`](https://github.com/quirq-ai/recipes/blob/main/src/qqrecipes/adapters/static_docs/qq_serve.mjs) · code · 3616 bytes

_Generated 2026-12-30 13:17 UTC from `main`._
