<!-- quirq-wiki-generated repo=hub dir=cli/test -->

# hub / cli/test

Source: [cli/test](https://github.com/quirq-ai/hub/tree/main/cli/test) in [hub](https://github.com/quirq-ai/hub).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### activityjournal.test.ts

The activity journal: every activity row also on disk, append-only, each once, catching up
after a restart (npm test). Automated test file.

[`cli/test/activityjournal.test.ts`](https://github.com/quirq-ai/hub/blob/main/cli/test/activityjournal.test.ts) · code · 6084 bytes

### agentshub.test.ts

"Connect Agents Hub" (agentshub.ts) against stand-ins for XO's GET /login, Clerk's token
endpoint, Launchpad's apps list and a hub's /healthz, with a stand-in for the usual Connect
(npm test). Automated test file.

[`cli/test/agentshub.test.ts`](https://github.com/quirq-ai/hub/blob/main/cli/test/agentshub.test.ts) · code · 23586 bytes

### agenttemplate.test.ts

The starter definition of an agent (npm test). Automated test file.

[`cli/test/agenttemplate.test.ts`](https://github.com/quirq-ai/hub/blob/main/cli/test/agenttemplate.test.ts) · code · 622 bytes

### autosync.test.ts

Autosync against a plain bare repository standing in for the hub (npm test). Automated test
file.

[`cli/test/autosync.test.ts`](https://github.com/quirq-ai/hub/blob/main/cli/test/autosync.test.ts) · code · 5980 bytes

### avatar.test.ts

Avatars: GitHub pictures fetched by the hub, initials (an org, a building) for everyone
else. Automated test file.

[`cli/test/avatar.test.ts`](https://github.com/quirq-ai/hub/blob/main/cli/test/avatar.test.ts) · code · 4005 bytes

### compat.test.ts

The CLI and hub protocol check (npm test). Automated test file.

[`cli/test/compat.test.ts`](https://github.com/quirq-ai/hub/blob/main/cli/test/compat.test.ts) · code · 4913 bytes

### device.test.ts

GitHub's device flow (run by the hub) against a stand-in for github.com (npm test).
Automated test file.

[`cli/test/device.test.ts`](https://github.com/quirq-ai/hub/blob/main/cli/test/device.test.ts) · code · 3549 bytes

### devicelogin.test.ts

The CLI's device sign-in against a stand-in hub (npm test). Automated test file.

[`cli/test/devicelogin.test.ts`](https://github.com/quirq-ai/hub/blob/main/cli/test/devicelogin.test.ts) · code · 4163 bytes

### dockerfile.test.ts

The image builds the CLI with only the module files it imports, copied one by one
(Dockerfile, the cli stage). A new import must be copied too (npm test). Automated test
file.

[`cli/test/dockerfile.test.ts`](https://github.com/quirq-ai/hub/blob/main/cli/test/dockerfile.test.ts) · code · 1101 bytes

### doctor.test.ts

hub doctor's checks, the PATH lines install-cli.sh prints, and the help added under a
permission refusal (npm test). Automated test file.

[`cli/test/doctor.test.ts`](https://github.com/quirq-ai/hub/blob/main/cli/test/doctor.test.ts) · code · 10598 bytes

### githubsignin.test.ts

Sign in to the website with GitHub, against stand-ins for github.com, its API and
SpacetimeDB's HTTP API (npm test). Automated test file.

[`cli/test/githubsignin.test.ts`](https://github.com/quirq-ai/hub/blob/main/cli/test/githubsignin.test.ts) · code · 7641 bytes

### hubbackup.test.ts

The hub backs up its own data folder while it runs, keeps the newest, and sub-hubs copy
those off the machine with a --keep window (npm test). Automated test file.

[`cli/test/hubbackup.test.ts`](https://github.com/quirq-ai/hub/blob/main/cli/test/hubbackup.test.ts) · code · 4369 bytes

### instancevault.test.ts

const INFO: CaptureInfo = { source: 'spacehub,proxy', services: ['spacehub', 'proxy'],
consistency: 'stopped-containers', createdAt: 1_700_000_000_000, coverage: { data: true,
runtime: true, configuration: true } }; const SECRET = 'private-oauth-secret-and-signing-
key'; const refusal = (code: number) => (error: unknown) => error instanceof
InstanceVaultError Automated test file.

[`cli/test/instancevault.test.ts`](https://github.com/quirq-ai/hub/blob/main/cli/test/instancevault.test.ts) · code · 23412 bytes

### refplan.test.ts

The GitHub sync's rules, on a plain git repository (npm test). Automated test file.

[`cli/test/refplan.test.ts`](https://github.com/quirq-ai/hub/blob/main/cli/test/refplan.test.ts) · code · 4241 bytes

### runnerstore.test.ts

The runner store: the same behaviour in memory and over the hub admin's SQL + reducer API
(npm test). Automated test file.

[`cli/test/runnerstore.test.ts`](https://github.com/quirq-ai/hub/blob/main/cli/test/runnerstore.test.ts) · code · 5705 bytes

### seal.test.ts

Runner tokens are sealed with SPACEHUB_SECRET_KEY before they reach the database (npm test).
Automated test file.

[`cli/test/seal.test.ts`](https://github.com/quirq-ai/hub/blob/main/cli/test/seal.test.ts) · code · 2066 bytes

### signin.test.ts

GitHub sign-in in front of stand-ins for GitHub's API and SpacetimeDB's HTTP API (npm test).
Automated test file.

[`cli/test/signin.test.ts`](https://github.com/quirq-ai/hub/blob/main/cli/test/signin.test.ts) · code · 13129 bytes

### url.test.ts

hub:// URLs and which token goes where (npm test). Automated test file.

[`cli/test/url.test.ts`](https://github.com/quirq-ai/hub/blob/main/cli/test/url.test.ts) · code · 3020 bytes

### visitor.test.ts

A visitor who is not signed in lands on the hub's front project (npm test). Automated test
file.

[`cli/test/visitor.test.ts`](https://github.com/quirq-ai/hub/blob/main/cli/test/visitor.test.ts) · code · 2662 bytes

### workerclient.test.ts

The Worker Protocol client (worker/1) against a stand-in runner (npm test). Automated test
file.

[`cli/test/workerclient.test.ts`](https://github.com/quirq-ai/hub/blob/main/cli/test/workerclient.test.ts) · code · 6232 bytes

### workers.test.ts

Runners and workers through space-hub's routes, in front of stand-in runners that speak
worker/1 and scope tokens like the Agents Hub (npm test). Automated test file.

[`cli/test/workers.test.ts`](https://github.com/quirq-ai/hub/blob/main/cli/test/workers.test.ts) · code · 31234 bytes

_Generated 2026-12-09 19:31 UTC from `main`._
