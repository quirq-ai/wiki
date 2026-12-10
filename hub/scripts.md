<!-- quirq-wiki-generated repo=hub dir=scripts -->

# hub / scripts

Source: [scripts](https://github.com/quirq-ai/hub/tree/main/scripts) in [hub](https://github.com/quirq-ai/hub).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### e2e.sh

End-to-end test: starts a throwaway SpacetimeDB on a spare port, publishes the module, then
drives the hub CLI, real git through git-remote-hub, and the web service's app API, as one
team: an owner, a member, someone not on the team yet, and an agent. scripts/e2e.sh (needs:
spacetime, git, node 22+, curl) Shebang `#!/usr/bin/env bash`. Functions: `cleanup`, `ok`,
`fail`, `expect_fail`, `check`, `has`, `same`, `commit`, `wait_for`, `as`.

[`scripts/e2e.sh`](https://github.com/quirq-ai/hub/blob/main/scripts/e2e.sh) · code · 10203 bytes

### install-cli.ps1

Ps1 file `install-cli.ps1`. Install the hub client on Windows, the Windows twin of install-
cli.sh: puts hub and git-remote-hub on your PATH. Needs Node 22+ and git. Run it from
PowerShell: irm https://raw.githubusercontent.com/quirq-ai/hub/main/scripts/install-cli.ps1
| iex scripts\install-cli.ps1 (from a checkout; npm's global prefix) scripts\install-cli.ps1
-Prefix C:\tools\hub Run it again any time to update; the saved login stays.

[`scripts/install-cli.ps1`](https://github.com/quirq-ai/hub/blob/main/scripts/install-cli.ps1) · code · 4306 bytes

### install-cli.sh

Install the hub client globally, the way gh is installed: puts hub and git-remote-hub on
your PATH. Needs Node 22+ and git. scripts/install-cli.sh (npm's global prefix)
scripts/install-cli.sh --prefix ~/.local Shebang `#!/usr/bin/env bash`. Fails fast (`set
-e`).

[`scripts/install-cli.sh`](https://github.com/quirq-ai/hub/blob/main/scripts/install-cli.sh) · code · 1952 bytes

### setup.sh

Install, build and publish the hub. scripts/setup.sh publish to the local server (spacetime
start) scripts/setup.sh maincloud publish to SpacetimeDB Maincloud The database name
defaults to "spacehub"; override with SPACEHUB_DB. Shebang `#!/usr/bin/env bash`. Fails fast
(`set -e`).

[`scripts/setup.sh`](https://github.com/quirq-ai/hub/blob/main/scripts/setup.sh) · code · 1126 bytes

_Generated 2026-12-10 21:29 UTC from `main`._
