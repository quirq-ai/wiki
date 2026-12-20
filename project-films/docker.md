<!-- quirq-wiki-generated repo=project-films dir=docker -->

# project-films / docker

Source: [docker](https://github.com/quirq-ai/project-films/tree/main/docker) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`docker/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/docker/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`docker/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/docker/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. One film of the writings batch: one film for each topic of
github.com/sharmasuraj0123/writings. It tells the main idea of the Docker articles (a front
page and four parts) from start to finish, so it has to stand on its own for someone who
will not read them. It plays on qtube and on YouTube.

[`docker/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/docker/BRIEF.md) · code · 5267 bytes

### FACTS.md

Markdown page “Facts”. Checked 16 Dec 2026. Article paths are in the clone at
sharmasuraj0123/writings@ad5445e (.src/writings/docker/). The articles read Docker Engine
29.9.2 (20 Oct 2026), containerd 2.4.2 and runc 1.5.2, and had no running engine: their
process tree and timings are marked as read from the code. This film has both, from a real
run.

[`docker/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/docker/FACTS.md) · code · 9877 bytes

### PUBLISH.md

Markdown document `PUBLISH.md`. title: How Docker works: what a container really is
description: You type docker run, and a moment later you seem to be inside a new computer.
This film follows that one command from Enter to exit, with the real numbers of a traced
run. It shows that a container is an ordinary process that can see very little, and that
five programs pass it along.

[`docker/PUBLISH.md`](https://github.com/quirq-ai/project-films/blob/main/docker/PUBLISH.md) · code · 448 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`docker/README.md`](https://github.com/quirq-ai/project-films/blob/main/docker/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “Docker · A field guide in plates”. Message. You type docker run and seem to
be inside a new computer. What is a container, really? An ordinary process that can see very
little. The open finds that out from outside; chapters I and II show who arranged it, in the
order it happened; chapter III shows what it costs, where it ends, and who is waiting for
it.

[`docker/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/docker/STORYBOARD.md) · code · 16089 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`docker/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/docker/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`docker/meta.json`](https://github.com/quirq-ai/project-films/blob/main/docker/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`docker/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/docker/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`docker/package.json`](https://github.com/quirq-ai/project-films/blob/main/docker/package.json) · code · 781 bytes

_Generated 2026-12-20 11:20 UTC from `main`._
