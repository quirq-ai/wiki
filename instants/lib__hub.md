<!-- quirq-wiki-generated repo=instants dir=lib/hub -->

# instants / lib/hub

Source: [lib/hub](https://github.com/quirq-ai/instants/tree/main/lib/hub) in [instants](https://github.com/quirq-ai/instants).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### commit.ts

Write one small file to the space project (INSTANTS_SPACE) as a commit on its branch,
straight over the hub's SpacetimeDB connection: read the head commit and only the trees on
the file's path, build the new blob, trees and commit, upload them and move the branch with
a compare-and-swap. A stale head (someone pushed meanwhile) retries from the new head.

[`lib/hub/commit.ts`](https://github.com/quirq-ai/instants/blob/main/lib/hub/commit.ts) · code · 10982 bytes

_Generated 2026-12-31 13:34 UTC from `main`._
