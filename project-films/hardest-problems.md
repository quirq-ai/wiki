<!-- quirq-wiki-generated repo=project-films dir=hardest-problems -->

# project-films / hardest-problems

Source: [hardest-problems](https://github.com/quirq-ai/project-films/tree/main/hardest-problems) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`hardest-problems/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/hardest-problems/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`hardest-problems/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/hardest-problems/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “The chain”. 1. Question: which unsolved problem would change mathematics the
most? 2. But change has to be counted, so start with something small: 1/7 repeats after six
digits, the longest run that seven allows. 3. Because 17 and 19 go their full distance too,
the natural question is: do primes like these ever run out? 4. Because Hooley proved in 1967
that they never do, there is an answer. But his proof starts with an if: if th.

[`hardest-problems/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/hardest-problems/BRIEF.md) · code · 5379 bytes

### FACTS.md

Markdown page “Facts”. Checked 16 Dec 2026. The article is hardest-problems/index.html in
the clone at .src/writings/, dated 21 Aug 2026; line numbers below are of its plain text
copy. Four of the ten problems have moved since it was written, so every state was read
again on the day, at its source. Runs are on this Mac with python 3.12.7 and numpy 2.5.4:
lab/run.sh, output in lab/out.txt. Step 4b was added in a second run the same day; the.

[`hardest-problems/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/hardest-problems/FACTS.md) · code · 17253 bytes

### PUBLISH.md

Markdown document `PUBLISH.md`.

[`hardest-problems/PUBLISH.md`](https://github.com/quirq-ai/project-films/blob/main/hardest-problems/PUBLISH.md) · code · 774 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`hardest-problems/README.md`](https://github.com/quirq-ai/project-films/blob/main/hardest-problems/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “The ten hardest problems · A field guide in plates”. Message. Which unsolved
problem would change mathematics the most? Fame cannot say, and use cannot say. A count can:
every result already written down that begins with "if this problem is true" moves on the
day the problem falls. On 16 December 2026 that count points at P versus NP.

[`hardest-problems/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/hardest-problems/STORYBOARD.md) · code · 16520 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`hardest-problems/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/hardest-problems/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`hardest-problems/meta.json`](https://github.com/quirq-ai/project-films/blob/main/hardest-problems/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`hardest-problems/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/hardest-problems/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`hardest-problems/package.json`](https://github.com/quirq-ai/project-films/blob/main/hardest-problems/package.json) · code · 781 bytes

_Generated 2026-12-26 12:01 UTC from `main`._
