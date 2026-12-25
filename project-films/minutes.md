<!-- quirq-wiki-generated repo=project-films dir=minutes -->

# project-films / minutes

Source: [minutes](https://github.com/quirq-ai/project-films/tree/main/minutes) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`minutes/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/minutes/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`minutes/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/minutes/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. An explainer in the quirq-ai repos batch, on github.com/quirq-
ai/minutes at 06be6ec. One made-up call is followed all the way: recorded on two tracks,
saved every second, turned into a transcript that knows who spoke, all on one machine. Every
product screen is a LOCAL RUN of that commit on this Mac, with a scratch home and data
folder (FACTS.md, "LOCAL RUN log").

[`minutes/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/minutes/BRIEF.md) · code · 2874 bytes

### FACTS.md

Markdown page “Minutes: the facts”. The single source of truth for the narrator, the plates
and every on-screen label. Checked on 18 Dec 2026 against the shallow clone .src/minutes
(github.com/quirq-ai/minutes, commit 06be6ec1b606ff708ff6c8ee389732a011c60d03, 17 Dec 2026,
"Compress recordings to save space") and against a LOCAL RUN of that commit on this Mac
(below). path:line is in .src/minutes/.

[`minutes/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/minutes/FACTS.md) · code · 13473 bytes

### PUBLISH.md

Markdown document `PUBLISH.md`. title: Minutes: record a call and get who said what, on your
own computer description: Minutes records a call in your browser with your side and the
other side on separate tracks, and saves it to disk every second. This film follows one
made-up call all the way: we stop the program in the middle and lose nothing, then a speech
model on the same computer writes a transcript that knows who spoke. tags: minutes, call re.

[`minutes/PUBLISH.md`](https://github.com/quirq-ai/project-films/blob/main/minutes/PUBLISH.md) · code · 503 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`minutes/README.md`](https://github.com/quirq-ai/project-films/blob/main/minutes/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “Minutes · A field guide in plates”. Message. Minutes is a small program you
run on your own computer and use in your browser. It records a call with your side and the
other side on separate tracks, hands every second to disk as it goes, so a stop in the
middle loses nothing, and writes down what was said with a speech model it fetches once, so
every line knows who spoke.

[`minutes/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/minutes/STORYBOARD.md) · code · 9951 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`minutes/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/minutes/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`minutes/meta.json`](https://github.com/quirq-ai/project-films/blob/main/minutes/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`minutes/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/minutes/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`minutes/package.json`](https://github.com/quirq-ai/project-films/blob/main/minutes/package.json) · code · 781 bytes

_Generated 2026-12-25 12:45 UTC from `main`._
