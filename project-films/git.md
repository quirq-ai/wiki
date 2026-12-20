<!-- quirq-wiki-generated repo=project-films dir=git -->

# project-films / git

Source: [git](https://github.com/quirq-ai/project-films/tree/main/git) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`git/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/git/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`git/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/git/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. The first film of the writings batch: one film for each topic of
github.com/sharmasuraj0123/writings. It tells the main idea of the three-part series "Git,
taken apart" from start to finish, so it has to stand on its own for someone who will not
read the articles. It plays on qtube and on YouTube.

[`git/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/git/BRIEF.md) · code · 2366 bytes

### FACTS.md

Markdown page “Facts”. Checked 16 Dec 2026. Article paths are in the clone at
sharmasuraj0123/writings@ad5445e (.src/writings/). The articles read git v2.55.0 (e9019fca,
29 June 2026). The newest release on the day is v2.56.1, so each claim was also checked
there, in raw files from github.com/git/git at that tag.

[`git/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/git/FACTS.md) · code · 6955 bytes

### PUBLISH.md

Markdown document `PUBLISH.md`. title: How Git works: what a commit really writes
description: You type git commit, and your work is saved. But what did Git just write? This
film follows one small repository from its first commit to a merge, a push and a mistake
undone, and shows that two ideas run all of it: files that never change, and one small
pointer that moves.

[`git/PUBLISH.md`](https://github.com/quirq-ai/project-films/blob/main/git/PUBLISH.md) · code · 446 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`git/README.md`](https://github.com/quirq-ai/project-films/blob/main/git/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “Git · A field guide in plates”. Message. You type git commit and your work is
saved; what did Git just write? A few new files that never change, and one small pointer,
moved. The first half makes history impossible to edit and cheap to keep, the second half
makes a branch one tiny file. Merging, pushing and getting lost work back are the same two
steps again.

[`git/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/git/STORYBOARD.md) · code · 14019 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`git/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/git/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`git/meta.json`](https://github.com/quirq-ai/project-films/blob/main/git/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`git/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/git/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`git/package.json`](https://github.com/quirq-ai/project-films/blob/main/git/package.json) · code · 781 bytes

_Generated 2026-12-20 11:20 UTC from `main`._
