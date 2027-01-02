<!-- quirq-wiki-generated repo=remote-build dir=cache/save -->

# remote-build / cache/save

Source: [cache/save](https://github.com/quirq-ai/remote-build/tree/main/cache/save) in [remote-build](https://github.com/quirq-ai/remote-build).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### action.yml

GitHub Action metadata (`action.yml`). Saves qqrbe's action cache to the GitHub Actions
cache, after pruning it (see cache/restore). Needs qqrbe on PATH. Run it only when the job
succeeded: qqrbe itself stores only successful runs, and a failed job's cache adds nothing
worth keeping.

[`cache/save/action.yml`](https://github.com/quirq-ai/remote-build/blob/main/cache/save/action.yml) · code · 1986 bytes

_Generated 2027-01-02 12:44 UTC from `main`._
