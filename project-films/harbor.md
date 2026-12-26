<!-- quirq-wiki-generated repo=project-films dir=harbor -->

# project-films / harbor

Source: [harbor](https://github.com/quirq-ai/project-films/tree/main/harbor) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`harbor/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/harbor/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`harbor/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/harbor/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. The Harbor film of the writings batch: one film for each topic of
github.com/sharmasuraj0123/writings. It tells the one idea that joins the four Harbor
articles, so it has to stand on its own for someone who will not read them. It plays on
qtube and on YouTube.

[`harbor/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/harbor/BRIEF.md) · code · 4928 bytes

### FACTS.md

Markdown page “Facts”. Checked 16 Dec 2026. The articles are .src/writings/harbor/
(sharmasuraj0123/writings@ad5445e). They read Harbor v2.15.4, with notes on v2.15.5 and
v2.16.0.

[`harbor/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/harbor/FACTS.md) · code · 11049 bytes

### PUBLISH.md

Markdown document `PUBLISH.md`. title: Harbor: why the disk is still full after you delete
an image description: You delete the only image in a project, Harbor says the project now
uses nothing, and the disk has not changed. This film follows one small image through a
push, a copy, two deletes and garbage collection, and shows why.

[`harbor/PUBLISH.md`](https://github.com/quirq-ai/project-films/blob/main/harbor/PUBLISH.md) · code · 533 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`harbor/README.md`](https://github.com/quirq-ai/project-films/blob/main/harbor/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “Harbor · A field guide in plates”. Message. You deleted an image and your
registry says the project uses nothing; why is the disk still full? Harbor writes every push
down twice: as files on the disk, named by their own bytes, and as rows in a database, which
say who uses them. A delete removes rows. The files wait for a job that nobody starts for
you.

[`harbor/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/harbor/STORYBOARD.md) · code · 16773 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`harbor/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/harbor/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`harbor/meta.json`](https://github.com/quirq-ai/project-films/blob/main/harbor/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`harbor/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/harbor/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`harbor/package.json`](https://github.com/quirq-ai/project-films/blob/main/harbor/package.json) · code · 781 bytes

_Generated 2026-12-26 12:01 UTC from `main`._
