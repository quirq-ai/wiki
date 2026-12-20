<!-- quirq-wiki-generated repo=project-films dir=chromium-ci -->

# project-films / chromium-ci

Source: [chromium-ci](https://github.com/quirq-ai/project-films/tree/main/chromium-ci) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`chromium-ci/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/chromium-ci/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`chromium-ci/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/chromium-ci/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. One film of the writings batch: one film for each topic of
github.com/sharmasuraj0123/writings. It tells the main idea of "CI/CD and releases", a
chapter of the Chromium series, from start to finish, so it has to stand on its own for
someone who will not read the articles. It plays on qtube and on YouTube.

[`chromium-ci/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/chromium-ci/BRIEF.md) · code · 6540 bytes

### FACTS.md

Markdown page “Facts”. Checked 16 Dec 2026. The articles are
sharmasuraj0123/writings@ad5445e: the front page of the Chromium series (chromium.txt) and
"CI/CD and releases" (ci-cd, below, with the line of the text copy), which reads Chromium at
f288fed6c601, 18 to 22 Sep 2026. Each claim was checked again in one of three places.

[`chromium-ci/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/chromium-ci/FACTS.md) · code · 14608 bytes

### PUBLISH.md

Markdown document `PUBLISH.md`. title: Shipping Chrome: how one change gets into your
browser description: Click in a greyed-out box and a cursor blinks, as if you could type. It
was a small mistake in Chrome, and someone had a fix.

[`chromium-ci/PUBLISH.md`](https://github.com/quirq-ai/project-films/blob/main/chromium-ci/PUBLISH.md) · code · 560 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`chromium-ci/README.md`](https://github.com/quirq-ai/project-films/blob/main/chromium-ci/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “Shipping Chrome · A field guide in plates”. Message. You can't type in a
greyed-out box, but click in it and a cursor blinks. It is a small mistake in Chrome, and
someone has a fix. How does one change get into Chrome? It passes the rules that travel with
the code. And a good one leaves a new rule behind.

[`chromium-ci/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/chromium-ci/STORYBOARD.md) · code · 15080 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`chromium-ci/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/chromium-ci/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`chromium-ci/meta.json`](https://github.com/quirq-ai/project-films/blob/main/chromium-ci/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`chromium-ci/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/chromium-ci/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`chromium-ci/package.json`](https://github.com/quirq-ai/project-films/blob/main/chromium-ci/package.json) · code · 781 bytes

_Generated 2026-12-20 11:20 UTC from `main`._
