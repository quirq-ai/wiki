<!-- quirq-wiki-generated repo=project-films dir=bash-parsing -->

# project-films / bash-parsing

Source: [bash-parsing](https://github.com/quirq-ai/project-films/tree/main/bash-parsing) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`bash-parsing/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/bash-parsing/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`bash-parsing/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/bash-parsing/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. One film of the writings batch: one film for each topic of
github.com/sharmasuraj0123/writings. It tells the main idea of the article "Parsing bash,
taken apart" to someone who will not read it. It plays on qtube and on YouTube.

[`bash-parsing/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/bash-parsing/BRIEF.md) · code · 4889 bytes

### FACTS.md

Markdown page “Facts”. Checked 16 Dec 2026. The article is in the clone at
sharmasuraj0123/writings (.src/writings/bash-parsing/index.html). It reads GNU bash 5.3
patch 20, which is still the newest bash on the day (ftp.gnu.org/gnu/bash: 5.3 of 30 July
2025, its patches 001 to 020, nothing after).

[`bash-parsing/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/bash-parsing/FACTS.md) · code · 11952 bytes

### PUBLISH.md

Markdown document `PUBLISH.md`. title: Parsing bash: why a space in a file name breaks your
command description: A line that should copy a file fails with "not a directory", and nobody
mentioned a directory. This film follows that one line through bash and shows that it is
read twice: once for its shape, and again, word by word, just before it runs. On the way it
shows why a space can cut a file name in two, why a command hidden in a file name stay.

[`bash-parsing/PUBLISH.md`](https://github.com/quirq-ai/project-films/blob/main/bash-parsing/PUBLISH.md) · code · 585 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`bash-parsing/README.md`](https://github.com/quirq-ai/project-films/blob/main/bash-parsing/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “Parsing bash · A field guide in plates”. Message. A line that should make a
dated copy of a file fails with "not a directory", and there is no directory in it. What did
your shell see? Your line, twice: once for its shape, before any value is looked at, and
again, word by word, just before it runs. The first reading is why a hidden command in a
file name stays asleep. The second is why a bare name falls apart at its space.

[`bash-parsing/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/bash-parsing/STORYBOARD.md) · code · 15278 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`bash-parsing/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/bash-parsing/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`bash-parsing/meta.json`](https://github.com/quirq-ai/project-films/blob/main/bash-parsing/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`bash-parsing/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/bash-parsing/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`bash-parsing/package.json`](https://github.com/quirq-ai/project-films/blob/main/bash-parsing/package.json) · code · 781 bytes

_Generated 2026-12-23 12:48 UTC from `main`._
