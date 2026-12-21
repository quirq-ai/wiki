<!-- quirq-wiki-generated repo=project-films dir=what-each-file-wants -->

# project-films / what-each-file-wants

Source: [what-each-file-wants](https://github.com/quirq-ai/project-films/tree/main/what-each-file-wants) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`what-each-file-wants/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/what-each-file-wants/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`what-each-file-wants/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/what-each-file-wants/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. One film of the writings batch: one film for each topic of
github.com/sharmasuraj0123/writings. It tells the main idea of "What Each File Wants" to
someone who will not read the article. It plays on qtube and on YouTube.

[`what-each-file-wants/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/what-each-file-wants/BRIEF.md) · code · 5845 bytes

### FACTS.md

Markdown page “What each file wants: the facts”. The single source of truth for the
narrator, the plates and every on-screen label. Checked on 16 December 2026. The article
(sharmasuraj0123/writings, what-each-file-wants, dated 9 October 2026) is the lead. Each
claim was then measured in the lab (lab/run.sh, output in lab/out.txt) or read at its
source.

[`what-each-file-wants/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/what-each-file-wants/FACTS.md) · code · 13947 bytes

### PUBLISH.md

Markdown document `PUBLISH.md`. title: What each file wants: which compression is best?
description: Which compression is best: zip, JPEG or MP4? This film opens its own folder and
gives each file in it the wrong compression, then the right one, then one too many, and ends
with the two questions to ask before you make any file smaller. The cat is Chelsea,
photographed by Stefan van der Walt (CC0).

[`what-each-file-wants/PUBLISH.md`](https://github.com/quirq-ai/project-films/blob/main/what-each-file-wants/PUBLISH.md) · code · 460 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`what-each-file-wants/README.md`](https://github.com/quirq-ai/project-films/blob/main/what-each-file-wants/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “What each file wants · A field guide in plates”. Message. Which compression
is best? None, until you know what the file is, and how it will be read. Every compression
is a guess about the file, so the first half asks what the file is. The smallest that
guesses right can still be the wrong one to keep, so the second half asks how it will be
read. Once both are answered the file is finished, and wants no more.

[`what-each-file-wants/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/what-each-file-wants/STORYBOARD.md) · code · 14883 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`what-each-file-wants/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/what-each-file-wants/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`what-each-file-wants/meta.json`](https://github.com/quirq-ai/project-films/blob/main/what-each-file-wants/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`what-each-file-wants/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/what-each-file-wants/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`what-each-file-wants/package.json`](https://github.com/quirq-ai/project-films/blob/main/what-each-file-wants/package.json) · code · 781 bytes

_Generated 2026-12-21 13:40 UTC from `main`._
