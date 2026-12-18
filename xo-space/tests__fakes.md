<!-- quirq-wiki-generated repo=xo-space dir=tests/fakes -->

# xo-space / tests/fakes

Source: [tests/fakes](https://github.com/quirq-ai/xo-space/tree/main/tests/fakes) in [xo-space](https://github.com/quirq-ai/xo-space).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### __init__.py

Fake agent CLIs: a test talks to a runtime's CLI with no model, no login and no cost (storm
design ch 06 §1). Classes: `FakeCli`. Functions: `scenario`, `by_prompt`, `expect`, `write`,
`answer`, `install`.

[`tests/fakes/__init__.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/fakes/__init__.py) · code · 5624 bytes

### acp_native.py

Python module `acp_native.py`. Functions: `catalog`, `models_probe`, `cases`, `transcript`.

[`tests/fakes/acp_native.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/fakes/acp_native.py) · code · 3953 bytes

### engine.py

The fake-CLI engine: plays a scripted scenario over newline-delimited JSON. Runnable as a
script via `if __name__ == '__main__'`. Classes: `Fake`. Functions: `matches`, `dig`,
`main`.

[`tests/fakes/engine.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/fakes/engine.py) · code · 24862 bytes

### host.py

A `Host` for runtime tests: the contract's callbacks with scripted answers. Classes:
`Launcher`, `ScriptedHost`.

[`tests/fakes/host.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/fakes/host.py) · code · 2682 bytes

### mcp_stdio.py

A model-free MCP server used by installed-CLI integration tests. Runnable as a script via
`if __name__ == '__main__'`. Functions: `main`.

[`tests/fakes/mcp_stdio.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/fakes/mcp_stdio.py) · code · 1034 bytes

_Generated 2026-12-18 11:43 UTC from `main`._
