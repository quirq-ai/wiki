<!-- quirq-wiki-generated repo=xo-space dir=services/coworker/updates -->

# xo-space / services/coworker/updates

Source: [services/coworker/updates](https://github.com/quirq-ai/xo-space/tree/main/services/coworker/updates) in [xo-space](https://github.com/quirq-ai/xo-space).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### __init__.py

Settings > Updates in the coworker UI: check the installed xo-space and xo-coworker against
a branch of their GitHub repositories, and update both. Functions: `running`, `status`,
`apply`, `latest_run`.

[`services/coworker/updates/__init__.py`](https://github.com/quirq-ai/xo-space/blob/main/services/coworker/updates/__init__.py) · code · 7006 bytes

### runner.sh

Update the installed xo-space and xo-coworker to the head of a branch, then restart both the
way the workspace's startup script does. Started by services/coworker/updates (Settings >
Updates) in its own session, so it outlives the backend it restarts; it can also be run by
hand Shebang `#!/usr/bin/env bash`. Functions: `state`, `finish`, `before`, `after`, `git_`,
`differs`, `listener`, `stop`, `serving`, `up`.

[`services/coworker/updates/runner.sh`](https://github.com/quirq-ai/xo-space/blob/main/services/coworker/updates/runner.sh) · code · 8659 bytes

_Generated 2026-12-21 13:41 UTC from `main`._
