<!-- quirq-wiki-generated repo=project-films dir=gh-cli -->

# project-films / gh-cli

Source: [gh-cli](https://github.com/quirq-ai/project-films/tree/main/gh-cli) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`gh-cli/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/gh-cli/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`gh-cli/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/gh-cli/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. One film of the writings batch: one film for each topic of
github.com/sharmasuraj0123/writings. It tells the main idea of "Anatomy of GitHub CLI" (who
owns the result of a command) through one pull request, and has to stand on its own for
someone who will not read the article. It plays on qtube and on YouTube.

[`gh-cli/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/gh-cli/BRIEF.md) · code · 4663 bytes

### FACTS.md

Markdown page “Facts”. Checked 16 Dec 2026. The article is "Anatomy of GitHub CLI", 13
October 2026, in the clone at sharmasuraj0123/writings@ad5445e (.src/writings/gh-cli/). It
read gh 2.102.0 (30 Sept 2026), which is also the copy on this Mac, so that is what the lab
runs. The newest release on the day is v2.107.0 (10 Dec 2026): every file named below was
read there too, and the steps are the same. Line numbers are v2.107.0's.

[`gh-cli/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/gh-cli/FACTS.md) · code · 10213 bytes

### PUBLISH.md

Markdown document `PUBLISH.md`. title: How GitHub CLI works: who really makes a pull request
description: When you type gh pr create, who really makes the pull request? This film
follows one drawing from your computer into a shared guide to birds, with the real messages
gh sent in a test run on one Mac.

[`gh-cli/PUBLISH.md`](https://github.com/quirq-ai/project-films/blob/main/gh-cli/PUBLISH.md) · code · 521 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`gh-cli/README.md`](https://github.com/quirq-ai/project-films/blob/main/gh-cli/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “GitHub CLI · A field guide in plates”. Message. You type gh pr create, and a
moment later there is a pull request on GitHub. Who made it? GitHub did. Git carried your
work there. gh asked. Everything a viewer has to know about the tool follows from that: why
it needs Git, why it can report a failure for something that worked, and why the page goes
on without it.

[`gh-cli/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/gh-cli/STORYBOARD.md) · code · 14978 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`gh-cli/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/gh-cli/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`gh-cli/meta.json`](https://github.com/quirq-ai/project-films/blob/main/gh-cli/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`gh-cli/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/gh-cli/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`gh-cli/package.json`](https://github.com/quirq-ai/project-films/blob/main/gh-cli/package.json) · code · 781 bytes

_Generated 2026-12-21 13:40 UTC from `main`._
