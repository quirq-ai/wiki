<!-- quirq-wiki-generated repo=xo-space dir=tests/fakes/opencode -->

# xo-space / tests/fakes/opencode

Source: [tests/fakes/opencode](https://github.com/quirq-ai/xo-space/tree/main/tests/fakes/opencode) in [xo-space](https://github.com/quirq-ai/xo-space).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### __init__.py

OpenCode's wire, as the fakes speak it.

[`tests/fakes/opencode/__init__.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/fakes/opencode/__init__.py) · code · 46 bytes

### acp.py

opencode acp over stdio: the agy fake's builders, plus what OpenCode sends differently.
Functions: `permission`.

[`tests/fakes/opencode/acp.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/fakes/opencode/acp.py) · code · 717 bytes

### cases.py

opencode acp as the conformance suite drives it: the plugin's hello to the gate, ACP's
handshake, then a case. Functions: `options`, `handshake`, `probes`, `per_model`, `catalog`,
`cases`.

[`tests/fakes/opencode/cases.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/fakes/opencode/cases.py) · code · 4239 bytes

### db.py

A schema-faithful opencode.db (v2.5.0 columns) with fixture rows. Functions: `path_in`,
`create`, `add_session`, `add_message`, `tool_part`, `write_session`.

[`tests/fakes/opencode/db.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/fakes/opencode/db.py) · code · 4910 bytes

### fakellm.py

A scripted OpenAI-compatible model: each request's last user text says what it does, and
every request is logged. Runnable as a script via `if __name__ == '__main__'`. Classes:
`Handler`. Functions: `text_of`, `plan`.

[`tests/fakes/opencode/fakellm.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/fakes/opencode/fakellm.py) · code · 5432 bytes

### plugin_harness.mjs

Loads XO's OpenCode plugin with a stub ctx; JSON commands on stdin, JSON results on stdout.

[`tests/fakes/opencode/plugin_harness.mjs`](https://github.com/quirq-ai/xo-space/blob/main/tests/fakes/opencode/plugin_harness.mjs) · code · 1990 bytes

### servers.py

Fake local model servers over httpx's mock transport. Classes: `Servers`. Functions:
`ollama`, `tool_call`, `serve`. Contains tests.

[`tests/fakes/opencode/servers.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/fakes/opencode/servers.py) · code · 1716 bytes

_Generated 2026-12-24 12:54 UTC from `main`._
