<!-- quirq-wiki-generated repo=project-films dir=platonic-representations/lab -->

# project-films / platonic-representations/lab

Source: [platonic-representations/lab](https://github.com/quirq-ai/project-films/tree/main/platonic-representations/lab) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### embed.swift

Swift file `embed.swift`. Shows 1,024 emoji to a model that sees and their names to models
that read, using only what ships with macOS, and saves each model's rows of numbers. swift
embed.swift <folder> The models: see_2019 Vision's image feature print, revision 1 (macOS
10.15, 2019). The system header calls it the print of the first image classifier. This is
the film's "model that sees". see_2023 The same request, revision 2 (macOS 14).

[`platonic-representations/lab/embed.swift`](https://github.com/quirq-ai/project-films/blob/main/platonic-representations/lab/embed.swift) · code · 5392 bytes

### measure.py

Asks every model for each thing's nearest neighbours and counts the ones they share.
Functions: `load`, `close`, `near`, `shared`, `score`, `shuffled`.

[`platonic-representations/lab/measure.py`](https://github.com/quirq-ai/project-films/blob/main/platonic-representations/lab/measure.py) · code · 5512 bytes

### out.txt

Txt file `out.txt`. macOS 15.4.1 (24E263), Swift version 6.1.2 things: 1024, from watch to
bearded person see_2019: 1024 rows of 2048 numbers see_2023: 1024 rows of 768 numbers drawn
18 ways: 3 sizes, 3 angles, 2 backgrounds read_sentence: 1024 rows of 512 numbers read_word:
1024 rows of 300 numbers names with no word the word model knows: 27 read_context: 1024 rows
of 512 numbers things: 1024 by luck alone: 10 / 1023 = 0.0098.

[`platonic-representations/lab/out.txt`](https://github.com/quirq-ai/project-films/blob/main/platonic-representations/lab/out.txt) · code · 3038 bytes

### run.sh

The Platonic representations film's lab. Shows 1,024 emoji to a model that sees and their
names to a model that reads, both part of macOS, asks each for a violin's ten nearest
neighbours, and counts how many are on both lists. Then the same for everything, with the
names shuffled, and with the test itself changed. Nothing is downloaded. Shebang
`#!/usr/bin/env bash`. Fails fast (`set -e`).

[`platonic-representations/lab/run.sh`](https://github.com/quirq-ai/project-films/blob/main/platonic-representations/lab/run.sh) · code · 1018 bytes

_Generated 2026-12-21 13:40 UTC from `main`._
