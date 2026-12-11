<!-- quirq-wiki-generated repo=space-hub dir=module/test -->

# space-hub / module/test

Source: [module/test](https://github.com/quirq-ai/space-hub/tree/main/module/test) in [space-hub](https://github.com/quirq-ai/space-hub).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### accounts.test.ts

Signing in with xo as the GitHub account connected to XO (xoLinkGithub), and second names: a
builder's xo username, or the name xo gave it before, shows the same space and works
wherever a name does (npm test). Automated test file.

[`module/test/accounts.test.ts`](https://github.com/quirq-ai/space-hub/blob/main/module/test/accounts.test.ts) · code · 10721 bytes

### collab.test.ts

Spaces, projects, collaborators and presence, run in SpacetimeDB's in-process module harness
(no server needed): npm test. Automated test file.

[`module/test/collab.test.ts`](https://github.com/quirq-ai/space-hub/blob/main/module/test/collab.test.ts) · code · 22651 bytes

### coord.test.ts

Repositories that coordinate others (a DEPS file, AGENTS.md, work items) and content
workspaces made of channels (folders with a README), as the app's workspace API shows them:
npm test. Automated test file.

[`module/test/coord.test.ts`](https://github.com/quirq-ai/space-hub/blob/main/module/test/coord.test.ts) · code · 11648 bytes

### explain.test.ts

Repo rooms (explain.ts): opened by the hub, questions from anyone signed in within the caps,
claimed and answered by connected agents. Run in SpacetimeDB's in-process module harness:
npm test. Automated test file.

[`module/test/explain.test.ts`](https://github.com/quirq-ai/space-hub/blob/main/module/test/explain.test.ts) · code · 9769 bytes

### invite.test.ts

Invite links to an org (createSpaceInvite, acceptSpaceInvite, revokeSpaceInvites), in
SpacetimeDB's in-process module harness: npm test. Automated test file.

[`module/test/invite.test.ts`](https://github.com/quirq-ai/space-hub/blob/main/module/test/invite.test.ts) · code · 4476 bytes

### runners.test.ts

Runners and workers (private, admin-only): run in SpacetimeDB's in-process module harness:
npm test. Automated test file.

[`module/test/runners.test.ts`](https://github.com/quirq-ai/space-hub/blob/main/module/test/runners.test.ts) · code · 4598 bytes

### sizes.test.ts

How much each project stores, run in SpacetimeDB's in-process module harness (no server
needed): npm test. Automated test file.

[`module/test/sizes.test.ts`](https://github.com/quirq-ai/space-hub/blob/main/module/test/sizes.test.ts) · code · 2867 bytes

### space.test.ts

SPACE.md goals and starting projects from templates (space.ts), in SpacetimeDB's in-process
module harness: npm test. Automated test file.

[`module/test/space.test.ts`](https://github.com/quirq-ai/space-hub/blob/main/module/test/space.test.ts) · code · 11617 bytes

### workspace.test.ts

The app's workspace API and the append_chat reducer, in SpacetimeDB's in-process module
harness (no server needed): npm test. Automated test file.

[`module/test/workspace.test.ts`](https://github.com/quirq-ai/space-hub/blob/main/module/test/workspace.test.ts) · code · 26092 bytes

### xo.test.ts

The admin claim and the xo store, run in SpacetimeDB's in-process module harness (no server
needed): npm test. Automated test file.

[`module/test/xo.test.ts`](https://github.com/quirq-ai/space-hub/blob/main/module/test/xo.test.ts) · code · 7898 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
