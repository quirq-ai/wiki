<!-- quirq-wiki-generated repo=xo-space dir=services/runtime_lifecycle -->

# xo-space / services/runtime_lifecycle

Source: [services/runtime_lifecycle](https://github.com/quirq-ai/xo-space/tree/main/services/runtime_lifecycle) in [xo-space](https://github.com/quirq-ai/xo-space).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### __init__.py

Install, update, uninstall, sign-in and sign-out for every runtime, one engine.

[`services/runtime_lifecycle/__init__.py`](https://github.com/quirq-ai/xo-space/blob/main/services/runtime_lifecycle/__init__.py) · code · 86 bytes

### contract.py

What a runtime's adapter declares for its lifecycle: `SPEC`, exported by
`adapters//lifecycle/__init__.py`. Classes: `SignIn`, `Credential`, `Legacy`,
`LifecycleSpec`, `LifecycleError`.

[`services/runtime_lifecycle/contract.py`](https://github.com/quirq-ai/xo-space/blob/main/services/runtime_lifecycle/contract.py) · code · 3660 bytes

### events.py

Who hears that an action through XO changed a runtime: `on_change` listeners (the advisory
re-reads it), and, on a sign-in, the Space agent's `account_listeners for that account kind
(ON_SIGN_IN = {"openai": fn}`), each given the runtime and its `Credential`, so no adapter
names another. Functions: `on_change`, `changed`.

[`services/runtime_lifecycle/events.py`](https://github.com/quirq-ai/xo-space/blob/main/services/runtime_lifecycle/events.py) · code · 2538 bytes

### jobs.py

Install, update, uninstall and sign-out, each a background job running its runtime's command
from the manifest (never from a request), one at a time per runtime. Classes: `Job`.
Functions: `get`, `last`, `start`, `boot_install`, `boot_install_required`, `in_use`.

[`services/runtime_lifecycle/jobs.py`](https://github.com/quirq-ai/xo-space/blob/main/services/runtime_lifecycle/jobs.py) · code · 10434 bytes

### legacy.py

The old Connect URLs each runtime's manifest declares (`legacy_paths`), served by the engine
with their old answers (the runtime's `Legacy` view and callback message), so core spells
none of them: `sign_in` paths take the stream (`?force=true drops a running sign-in first),
/callback` (paste-code runtimes) and DELETE; `update` paths stream the update job in the old
Connect install events (`installing, install_log, done or error`). Functions: `router`.

[`services/runtime_lifecycle/legacy.py`](https://github.com/quirq-ai/xo-space/blob/main/services/runtime_lifecycle/legacy.py) · code · 2953 bytes

### registry.py

Every runtime with a lifecycle: an adapter with a `lifecycle` capability (its `SPEC) and the
lifecycle` block of its manifest. Classes: `Runtime`. Functions: `version_of`,
`cli_installed`, `runtimes`, `get`.

[`services/runtime_lifecycle/registry.py`](https://github.com/quirq-ai/xo-space/blob/main/services/runtime_lifecycle/registry.py) · code · 2802 bytes

### signin.py

Signing a runtime in through its own CLI, on a pseudo-terminal, streamed as SSE frames:
`session, auth_url, stdout, then done or error` (the shape the old Connect dialogs read, so
one component serves every runtime). Classes: `CodeBody`, `_Session`. Functions: `sse`,
`strip_ansi`, `frame`, `error_frame`, `stream`, `submit`, `cancel`.

[`services/runtime_lifecycle/signin.py`](https://github.com/quirq-ai/xo-space/blob/main/services/runtime_lifecycle/signin.py) · code · 13869 bytes

### state.py

A runtime's lifecycle state, derived from its binary on PATH, its local login check and the
job XO runs on it, if any. Functions: `state`.

[`services/runtime_lifecycle/state.py`](https://github.com/quirq-ai/xo-space/blob/main/services/runtime_lifecycle/state.py) · code · 1882 bytes

### views.py

The sign-in's events as the engine's own frames (`standard`), and the pieces a runtime's
`Legacy.view` reuses. Functions: `error_event`, `render`, `standard`. Built with FastAPI.

[`services/runtime_lifecycle/views.py`](https://github.com/quirq-ai/xo-space/blob/main/services/runtime_lifecycle/views.py) · code · 1619 bytes

_Generated 2026-12-08 17:18 UTC from `main`._
