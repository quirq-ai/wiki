<!-- quirq-wiki-generated repo=project-films dir=chromium-deps -->

# project-films / chromium-deps

Source: [chromium-deps](https://github.com/quirq-ai/project-films/tree/main/chromium-deps) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`chromium-deps/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`chromium-deps/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. One film of the writings batch: one film for each topic of
github.com/sharmasuraj0123/writings. It tells the main idea of "DEPS and goma", a chapter of
the Chromium series, from start to finish, so it has to stand on its own for someone who
will not read the articles. It plays on qtube and on YouTube.

[`chromium-deps/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/BRIEF.md) · code · 6770 bytes

### FACTS.md

Markdown page “Building Chromium: the facts”. The one place the voice, the plates and the
labels take their claims from. Read and measured on 16 December 2026. Public pages only, no
sign-in.

[`chromium-deps/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/FACTS.md) · code · 15348 bytes

### PUBLISH.md

Markdown document `PUBLISH.md`. title: Building Chromium: one browser from hundreds of
projects description: Open a scanned letter in Chrome, and a separate project, PDFium, draws
the page. This film follows one small change to PDFium into the browser, from the line a
robot writes in a file to Chromium's main code, 34 minutes later.

[`chromium-deps/PUBLISH.md`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/PUBLISH.md) · code · 552 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`chromium-deps/README.md`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “Building Chromium · A field guide in plates”. Message. You open a scanned
letter, and a project of its own, PDFium, draws the page. Chrome is made of hundreds of
these, and all of them keep changing. Two habits hold it together: every version is written
down in one file, and no piece is compiled twice. The film follows one change to PDFium
through both, from the line that a robot writes at 09:14 to the finished build, in at 09:48.

[`chromium-deps/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/STORYBOARD.md) · code · 14482 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`chromium-deps/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`chromium-deps/meta.json`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`chromium-deps/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`chromium-deps/package.json`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/package.json) · code · 781 bytes

_Generated 2026-12-20 11:20 UTC from `main`._
