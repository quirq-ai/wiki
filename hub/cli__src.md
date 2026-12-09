<!-- quirq-wiki-generated repo=hub dir=cli/src -->

# hub / cli/src

Source: [cli/src](https://github.com/quirq-ai/hub/tree/main/cli/src) in [hub](https://github.com/quirq-ai/hub).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### activityjournal.ts

The activity journal: every activity row the hub records, also written to files on the hub's
own disk, append-only, so the feed's history is kept even apart from the database. Nothing
here ever deletes or rewrites a line.

[`cli/src/activityjournal.ts`](https://github.com/quirq-ai/hub/blob/main/cli/src/activityjournal.ts) · code · 8931 bytes

### admin.ts

The web service acting as the hub admin (the identity that owns the database, whose token
the entrypoint hands it), over SpacetimeDB's HTTP API on the internal port: SQL reads of
private tables, reducer calls and new identities. Shared by the xo API (xo.ts) and GitHub
sign-in (signin.ts), with their small JSON-over-HTTP helpers. Notable exports: `json`,
`readJson`, `stdb`, `select`, `call`, `newIdentity`, `Reply`, `AdminHttp`.

[`cli/src/admin.ts`](https://github.com/quirq-ai/hub/blob/main/cli/src/admin.ts) · code · 3617 bytes

### agentrun.ts

hub agent run: an agent at work. One folder holds every project of the hub, its home (the
project with its name) among them, kept current by autosync and pushing as the agent:
<dir>/<agent>/... its home: instructions, memory, skills <dir>/<project>/... every other
project The connection shows the agent as running ("agent" presence, with the host).
Projects made while it runs are cloned and followed too.

[`cli/src/agentrun.ts`](https://github.com/quirq-ai/hub/blob/main/cli/src/agentrun.ts) · code · 2916 bytes

### agentshub.ts

"Connect Agents Hub": one button that finds the person's Agents Hub on Launchpad and
connects it as their runner. Served by the web service.

[`cli/src/agentshub.ts`](https://github.com/quirq-ai/hub/blob/main/cli/src/agentshub.ts) · code · 25659 bytes

### agenttemplate.ts

The starter definition `hub agent create` puts in an agent's home project, in the xo-agent-
template layout. Owners rewrite it; the agent keeps MEMORY.md and memory/ current as it
works (autosync pushes them). Notable exports: `agentTemplate`.

[`cli/src/agenttemplate.ts`](https://github.com/quirq-ai/hub/blob/main/cli/src/agenttemplate.ts) · code · 1876 bytes

### app.ts

The hub's app: open-chat's interface over the whole hub. The proxy sends the hub's own pages
here; the module still renders raw files and the guide.

[`cli/src/app.ts`](https://github.com/quirq-ai/hub/blob/main/cli/src/app.ts) · code · 12419 bytes

### autosync.ts

Autosync keeps a working copy and its branch on the hub converged while several agents edit
the same space. Each step: 1. commits every local change (git add -A) as one checkpoint
commit; 2. if the hub's branch holds commits this copy lacks, rebases the local commits onto
it (git pull --rebase); 3. pushes when this copy is ahead. `space sync --watch --auto` runs
a step every few seconds and on every push the hub reports.

[`cli/src/autosync.ts`](https://github.com/quirq-ai/hub/blob/main/cli/src/autosync.ts) · code · 11135 bytes

### avatar.ts

Avatars for the app: GET /-/avatar/<name> answers with an image for any builder, org or
agent.

[`cli/src/avatar.ts`](https://github.com/quirq-ai/hub/blob/main/cli/src/avatar.ts) · code · 5348 bytes

### cli.ts

hub: the client for a hub server, shaped like gh. A hub belongs to one team: `auth` says who
you are, `member` manages the team, `project` (alias `repo`) manages its git projects and
`agent` its agents. Moving code is plain git through git-remote-hub, on a remote always
named hub that points at a hub URL (hub://data.quirq.dev/<project>).

[`cli/src/cli.ts`](https://github.com/quirq-ai/hub/blob/main/cli/src/cli.ts) · code · 54492 bytes

### compat.ts

Does this CLI match the hub it talks to? The hub reports the client protocol it speaks
(module/src/protocol.ts, through the client_protocol procedure). On a mismatch the CLI stops
with what to do, instead of failing on a table or column it cannot read. Notable exports:
`protocolProblem`, `unreadableData`, `isDecodeError`, `UPDATE_COMMAND`,
`UPDATE_COMMAND_WINDOWS`, `updateCommand`, `HubProtocol`.

[`cli/src/compat.ts`](https://github.com/quirq-ai/hub/blob/main/cli/src/compat.ts) · code · 2507 bytes

### config.ts

Where the hub lives and who you are there. Stored in ~/.hub/config.json (override the folder
with SPACEHUB_HOME). Tokens are kept per server because each SpacetimeDB server issues its
own identities. Notable exports: `configFile`, `normalizeServer`, `loadConfig`,
`saveSettings`, `saveToken`, `removeToken`, `githubLogin`, `Config`, and 2 more.

[`cli/src/config.ts`](https://github.com/quirq-ai/hub/blob/main/cli/src/config.ts) · code · 2911 bytes

### conn.ts

One connection to the hub's database plus small read helpers. Reads are short-lived
subscriptions: subscribe, take what arrived, unsubscribe. Notable exports: `quietSdkLogs`,
`connectTo`, `hubProtocol`, `connect`, `snapshot`, `findProject`, `listProjects`,
`listMembers`, and 9 more.

[`cli/src/conn.ts`](https://github.com/quirq-ai/hub/blob/main/cli/src/conn.ts) · code · 6877 bytes

### device.ts

GitHub's device flow, run by the hub for its OAuth App (signin.ts): the hub asks GitHub for
a code, the CLI shows it, the person enters it on github.com and says yes, and the hub,
polling GitHub with the device code only it holds, receives a token with no scopes. The
token never leaves the hub, so no other server can be handed it to replay here.

[`cli/src/device.ts`](https://github.com/quirq-ai/hub/blob/main/cli/src/device.ts) · code · 4773 bytes

### devicelogin.ts

The CLI's side of a hub's device sign-in (signin.ts): ask the hub for a GitHub code, show
it, then ask the hub until GitHub has said yes. GitHub gives the token to the hub; it never
passes through here. Notable exports: `deviceSignIn`.

[`cli/src/devicelogin.ts`](https://github.com/quirq-ai/hub/blob/main/cli/src/devicelogin.ts) · code · 2999 bytes

### doctor.ts

hub doctor: is this machine set up? Where the CLI is installed, whether the shell finds it,
whether the install survives a restart, whether it matches the hub, and who it is signed in
as. Each check says what to run when it fails. The checks are pure (tested); cli.ts gathers
the facts. Notable exports: `binDir`, `isInside`, `findOnPath`, `shellRc`, `pathFix`,
`pathCheck`, `restartCheck`, `hubCheck`, and 7 more.

[`cli/src/doctor.ts`](https://github.com/quirq-ai/hub/blob/main/cli/src/doctor.ts) · code · 8569 bytes

### git.ts

Thin wrappers over git plumbing: list objects to send, read raw objects, check which objects
exist, and write fetched objects back as a packfile. Notable exports: `git`,
`objectsToSend`, `presentObjects`, `PackWriter`, `RawObject`.

[`cli/src/git.ts`](https://github.com/quirq-ai/hub/blob/main/cli/src/git.ts) · code · 6712 bytes

### github.ts

GitHub to the hub, for the web service: - GitHub's API: an account, its public repositories,
one repository; - mirrorProject: bring one project in step with a GitHub repository by
refplan's rules (work done on the hub is never thrown away); - GithubSync: keep the hub in
step with the GitHub user or organization it is linked to, as the hub admin, on request and
every so often.

[`cli/src/github.ts`](https://github.com/quirq-ai/hub/blob/main/cli/src/github.ts) · code · 13980 bytes

### githubsignin.ts

Sign up and sign in to this website with GitHub, served by the web service: GET
/-/login/github?next=/path off to GitHub, to approve the hub's OAuth App GET
/-/login/github/callback back from it, signed in as that account's person The same OAuth App
and the same people as the CLI's sign-in (signin.ts): a GitHub account's person is named
after its login, made on the first sign-in, and its hub token goes only into the HttpOnly

[`cli/src/githubsignin.ts`](https://github.com/quirq-ai/hub/blob/main/cli/src/githubsignin.ts) · code · 4999 bytes

### hubbackup.ts

Optionally, the hub also keeps backups of itself on its own disk, with no downtime: on a
schedule the web service copies the hub's data folder (SPACEHUB_DATA_ROOT, /data in the
server image) while SpacetimeDB runs, and keeps the newest copies in a vault that connected
sub-hubs copy too (instanceruntime.ts). Off by default: backups are kept off the hub, by
sub-hubs that copy its data folder live (hubdata.ts).

[`cli/src/hubbackup.ts`](https://github.com/quirq-ai/hub/blob/main/cli/src/hubbackup.ts) · code · 11728 bytes

### hubdata.ts

The hub's data folder (SPACEHUB_DATA_ROOT, /data in the server image), read live while
SpacetimeDB runs, for the hub's own backups (hubbackup.ts). SpacetimeDB keeps each database
as an append-only commit log beside its snapshots, so a copy taken while it writes is like
the state after a crash: it starts from the last whole transaction. The commit logs are
listed and copied last, so they reach at least as far as the snapshots before them.

[`cli/src/hubdata.ts`](https://github.com/quirq-ai/hub/blob/main/cli/src/hubdata.ts) · code · 928 bytes

### hubsync.ts

The whole hub in one folder: a clone of every project side by side, kept current by one
process with one connection. <dir>/.hub/hub.json {"hub": "<server>", "projects": ["site",
...]} <dir>/<project>/ a normal clone with its hub remote `hub sync` once fast-forwards
every project (cloning new ones); --watch does it on every push; --auto runs autosync in
every project. A conflict pauses only its project; the others carry on.

[`cli/src/hubsync.ts`](https://github.com/quirq-ai/hub/blob/main/cli/src/hubsync.ts) · code · 8771 bytes

### instancevault.ts

Immutable full-deployment bundles. The capture adapter establishes cold consistency; this
layer preserves and verifies every prepared private byte. Notable exports: `backupKind`,
`canonicalPath`, `InstanceVaultError`, `InstanceVault`, `DEFAULT_INSTANCE_VAULT_BYTES`,
`MAX_INSTANCE_FILES`, `Coverage`, `Consistency`, and 8 more.

[`cli/src/instancevault.ts`](https://github.com/quirq-ai/hub/blob/main/cli/src/instancevault.ts) · code · 40364 bytes

### permission.ts

The hub refuses with "permission denied: only owners of this hub can do this". The CLI adds
who it is signed in as and who the owners are, so the refusal says where to go next. Notable
exports: `isRefusal`, `permissionHelp`.

[`cli/src/permission.ts`](https://github.com/quirq-ai/hub/blob/main/cli/src/permission.ts) · code · 845 bytes

### refplan.ts

What a GitHub sync changes in one project. Each ref is seen three ways: GitHub's value now
(G), the hub's value now (H), and GitHub's value at the last sync (L, from ref_sync).

[`cli/src/refplan.ts`](https://github.com/quirq-ai/hub/blob/main/cli/src/refplan.ts) · code · 5291 bytes

### remote.ts

git-remote-hub: lets plain git talk to a hub. git clone -o hub hub://data.quirq.dev/notes
git push hub main git fetch hub git starts this program for any hub:// URL and speaks the
remote helper protocol on stdin/stdout (see `man gitremote-helpers`). We implement the
`list`, `fetch` and `push` capabilities on top of the hub module's reducers and
subscriptions.

[`cli/src/remote.ts`](https://github.com/quirq-ai/hub/blob/main/cli/src/remote.ts) · code · 11457 bytes

### runnerstore.ts

Where the web service keeps each person's runners and the workers launched from chats: the
module's private `runner` and `worker` tables, read over the hub admin's SQL and written
through its admin-only reducers (admin.ts), like github_account. A Runner never carries its
token; sealedTokenOf is the only way to it. memoryStore is the same behaviour in memory, for
tests.

[`cli/src/runnerstore.ts`](https://github.com/quirq-ai/hub/blob/main/cli/src/runnerstore.ts) · code · 9995 bytes

### seal.ts

Runner tokens are sealed before they reach the database: AES-256-GCM with
SPACEHUB_SECRET_KEY, which lives in the environment and not in /data, so the hub's backups
(sub-hubs copy /data) hold only ciphertext. A sealed value is base64 of iv (12 bytes) |
ciphertext | tag (16 bytes). Notable exports: `sealKey`, `sealKeyOrOff`, `seal`, `open`.

[`cli/src/seal.ts`](https://github.com/quirq-ai/hub/blob/main/cli/src/seal.ts) · code · 2282 bytes

### signin.ts

Sign up and sign in with GitHub, served by the web service.

[`cli/src/signin.ts`](https://github.com/quirq-ai/hub/blob/main/cli/src/signin.ts) · code · 13495 bytes

### url.ts

Hub URLs. A hub remote is always called "hub" and always points at a hub URL:
hub://data.quirq.dev/notes a project on a named hub hub:notes a project on the hub you are
logged in to (data.quirq.dev unless you chose another) URLs we write always name the host,
so a clone keeps working whatever server the CLI is logged in to later.

[`cli/src/url.ts`](https://github.com/quirq-ai/hub/blob/main/cli/src/url.ts) · code · 2950 bytes

### visitor.ts

Where a visitor who is not signed in lands from the hub's own address (/): the project
SPACEHUB_VISITOR_HOME names, once it is on this hub. Unset or "off" keeps the hub's home
page for everyone. Signed in, / is always the hub's home page. Notable exports:
`visitorHome`, `forgetVisitorLanding`, `visitorLanding`.

[`cli/src/visitor.ts`](https://github.com/quirq-ai/hub/blob/main/cli/src/visitor.ts) · code · 1843 bytes

### web.ts

hub web service: the write side of the web UI.

[`cli/src/web.ts`](https://github.com/quirq-ai/hub/blob/main/cli/src/web.ts) · code · 31084 bytes

### workerclient.ts

The Worker Protocol (worker/1): how space-hub reaches a runner, whatever runs the workers
behind it (docs/specs/2026-11-03-workers-on-your-own-runners-design.md §5). Nothing here
knows a vendor.

[`cli/src/workerclient.ts`](https://github.com/quirq-ai/hub/blob/main/cli/src/workerclient.ts) · code · 7123 bytes

### workers.ts

Workers on your own runners, served by the web service (docs/specs/2026-11-03-workers-on-
your-own-runners-design.md). A person connects runners (services that speak the Worker
Protocol, workerclient.ts) and launches workers from a project's chat on one of them; every
member of the hub follows the worker there.

[`cli/src/workers.ts`](https://github.com/quirq-ai/hub/blob/main/cli/src/workers.ts) · code · 29275 bytes

_Generated 2026-12-09 19:31 UTC from `main`._
