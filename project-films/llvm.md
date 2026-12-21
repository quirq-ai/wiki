<!-- quirq-wiki-generated repo=project-films dir=llvm -->

# project-films / llvm

Source: [llvm](https://github.com/quirq-ai/project-films/tree/main/llvm) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`llvm/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/llvm/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`llvm/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/llvm/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. One film of the writings batch: one film for each topic of
github.com/sharmasuraj0123/writings. It tells the main idea of the six-part series "LLVM,
taken apart" from start to finish, so it has to stand on its own for someone who will not
read the articles. It plays on qtube and on YouTube.

[`llvm/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/llvm/BRIEF.md) · code · 6166 bytes

### FACTS.md

Markdown page “Facts”. Checked 16 Dec 2026. Article paths are in the clone at
sharmasuraj0123/writings@ad5445e (.src/writings/llvm/: the hub and the parts ir, clang,
optimizer, isel, machine-code, project). The articles read LLVM 23.1.4 and ran no LLVM
compiler: every listing of sum in them is a reconstruction, and they say so.

[`llvm/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/llvm/FACTS.md) · code · 12137 bytes

### PUBLISH.md

Markdown document `PUBLISH.md`. title: How LLVM works: from six lines of C to the bytes a
chip runs description: A chip can't read a single line of your code, so how can it run it?
This film follows one small C function through a real compiler: cut into words, hung in a
tree, written as a list of 33 steps, improved by more than a hundred passes, and fitted to
the chip as 164 bytes. On the way it shows what LLVM is, why a longer list can be six time.

[`llvm/PUBLISH.md`](https://github.com/quirq-ai/project-films/blob/main/llvm/PUBLISH.md) · code · 615 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`llvm/README.md`](https://github.com/quirq-ai/project-films/blob/main/llvm/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “LLVM · A field guide in plates”. Message. Six lines of code add up a thousand
numbers, but the chip that does the adding can't read a single one of them. So how can it
run them? It doesn't. A compiler rewrites them again and again, each time closer to the
chip, until only bytes are left. One rule holds all the way: change anything except the
answer.

[`llvm/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/llvm/STORYBOARD.md) · code · 15792 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`llvm/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/llvm/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`llvm/meta.json`](https://github.com/quirq-ai/project-films/blob/main/llvm/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`llvm/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/llvm/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`llvm/package.json`](https://github.com/quirq-ai/project-films/blob/main/llvm/package.json) · code · 781 bytes

_Generated 2026-12-21 13:40 UTC from `main`._
