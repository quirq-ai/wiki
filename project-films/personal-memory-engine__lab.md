<!-- quirq-wiki-generated repo=project-films dir=personal-memory-engine/lab -->

# project-films / personal-memory-engine/lab

Source: [personal-memory-engine/lab](https://github.com/quirq-ai/project-films/tree/main/personal-memory-engine/lab) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### memory.mjs

A small copy of the recipe, to see it work: catch a remark, lock it, find it a week later by
meaning, then change your mind. Our own code, not the project's: the line in the file, the
lock and the rule for a corrected fact follow its source at v3.3.0; the model is the Mac's.
node memory.mjs texts <folder> writes the lines the model has to read node memory.mjs
<folder> the run.

[`personal-memory-engine/lab/memory.mjs`](https://github.com/quirq-ai/project-films/blob/main/personal-memory-engine/lab/memory.mjs) · code · 9266 bytes

### notes.txt

Txt file `notes.txt`. 06-02 10:12 | No calls before ten. I walk my daughter to school. 06-02
10:20 | Ship the fix for the export button first. 06-02 11:05 | School closes at noon on
Friday. 06-02 11:40 | Use metres, not feet, in every drawing. 06-02 14:02 | The review of
the budget needs the new figures. 06-02 15:31 | Find a costume for the school play by the
12th. 06-02 16:10 | I like short answers. One paragraph is plenty. 06-03 10:08 |.

[`personal-memory-engine/lab/notes.txt`](https://github.com/quirq-ai/project-films/blob/main/personal-memory-engine/lab/notes.txt) · code · 2209 bytes

### numbers.swift

Swift file `numbers.swift`. Turns each line of a text file into numbers that say what the
line is about, with two models that ship with macOS. Nothing is downloaded and nothing is
sent. swift numbers.swift <texts.txt> <folder> context.f32 NLContextualEmbedding, the
average over the tokens of the line (512 numbers). The film's stand-in for the engine's own
model, bge-small-en-v1.5 (384).

[`personal-memory-engine/lab/numbers.swift`](https://github.com/quirq-ai/project-films/blob/main/personal-memory-engine/lab/numbers.swift) · code · 1774 bytes

### out.txt

Txt file `out.txt`. macOS 15.4.1 (24E263), Apple M4 Max, node v23.3.0 network: off for every
step below 86 lines, 512 numbers each from the model that reads in context, 512 from the
older one.

[`personal-memory-engine/lab/out.txt`](https://github.com/quirq-ai/project-films/blob/main/personal-memory-engine/lab/out.txt) · code · 4488 bytes

### picture.json

JSON document `picture.json` whose top-level keys are `remark`, `near`. Structured data
consumed by the surrounding app or tooling.

[`personal-memory-engine/lab/picture.json`](https://github.com/quirq-ai/project-films/blob/main/personal-memory-engine/lab/picture.json) · code · 3528 bytes

### picture.mjs

The numbers two drawings are made from, out of a finished run of the lab: the 512 numbers of
the remark (the trace in frame 07) and how like the question each of the forty remarks is
(their distance from the middle of the map in frame 13). node lab/picture.mjs <the folder
run.sh filled> writes lab/picture.json.

[`personal-memory-engine/lab/picture.mjs`](https://github.com/quirq-ai/project-films/blob/main/personal-memory-engine/lab/picture.mjs) · code · 1468 bytes

### recount.py

Counts the rows of the project's own raw result (run of 17 June 2026): after a fact changed,
which sentence came back first, the old one or its correction?

[`personal-memory-engine/lab/recount.py`](https://github.com/quirq-ai/project-films/blob/main/personal-memory-engine/lab/recount.py) · code · 1764 bytes

### run.sh

The memory film's lab. A small copy of the recipe, with the network switched off: a remark
is caught in a file, locked, turned into numbers, found a week later among forty, and then
corrected. Made-up remarks, pinned dates, a scratch HOME. Our code, not the project's.
Shebang `#!/usr/bin/env bash`. Functions: `offline`. Fails fast (`set -e`).

[`personal-memory-engine/lab/run.sh`](https://github.com/quirq-ai/project-films/blob/main/personal-memory-engine/lab/run.sh) · code · 1563 bytes

_Generated 2026-12-21 13:40 UTC from `main`._
