<!-- quirq-wiki-generated repo=project-films dir=jepa/lab -->

# project-films / jepa/lab

Source: [jepa/lab](https://github.com/quirq-ai/project-films/tree/main/jepa/lab) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### data.json

Large text file (521.3 KB), over the generator's 256 KB parse cap. Only a prefix was
inspected.

[`jepa/lab/data.json`](https://github.com/quirq-ai/project-films/blob/main/jepa/lab/data.json) · huge · 533831 bytes

### more.json

JSON document `more.json` whose top-level keys are `arms`, `trace`. Structured data consumed
by the surrounding app or tooling.

[`jepa/lab/more.json`](https://github.com/quirq-ai/project-films/blob/main/jepa/lab/more.json) · code · 7870 bytes

### more.py

The JEPA film's lab, part two: the numbers a few frames draw, from the same seed-0 networks.

[`jepa/lab/more.py`](https://github.com/quirq-ai/project-films/blob/main/jepa/lab/more.py) · code · 3917 bytes

### more.txt

Txt file `more.txt`. none same networks as data.json: largest difference in the three
descriptions 0.00005 none clip 8, 10, 12 written about picture 3 +1.62 +0.59 -0.01 -1.18
-0.69 +1.03 +0.08 -1.45 guessed from 1 and 2 +1.62 +0.58 -0.01 -1.18 -0.69 +1.03 +0.08 -1.45
error 0.000009 none cup at place 12 +1.62 +0.58 -0.00 -1.18 -0.69 +1.04 +0.08 -1.45 no cup
+1.62 +0.59 -0.01 -1.18 -0.69 +1.04 +0.07 -1.44 none trace, cup at 4 5 6 7 8 9 10.

[`jepa/lab/more.txt`](https://github.com/quirq-ai/project-films/blob/main/jepa/lab/more.txt) · code · 3221 bytes

### out.txt

Txt file `out.txt`. Python 3.12.7, torch 2.15.0, Darwin arm64, device mps 5 seeds, 1200
steps of 256 clips each; a description is 8 numbers.

[`jepa/lab/out.txt`](https://github.com/quirq-ai/project-films/blob/main/jepa/lab/out.txt) · code · 11123 bytes

### run.sh

The JEPA film's lab (toy.py and more.py say what they are). Made-up pictures, fixed seeds, a
scratch HOME. Needs a Python 3 with torch: name it in PY. On another machine or chip the
last digits can move. Shebang `#!/usr/bin/env bash`. Functions: `run`. Fails fast (`set
-e`).

[`jepa/lab/run.sh`](https://github.com/quirq-ai/project-films/blob/main/jepa/lab/run.sh) · code · 639 bytes

### toy.py

The JEPA film's lab: one small world, a cup on a table with leaves in the window behind it.
Runnable as a script via `if __name__ == '__main__'`. Classes: `Reader`. Functions:
`photos`, `clips`, `fresh`, `mlp`, `one_size`, `same`, `off_round`, `slope`, and 6 more.

[`jepa/lab/toy.py`](https://github.com/quirq-ai/project-films/blob/main/jepa/lab/toy.py) · code · 16415 bytes

_Generated 2026-12-22 13:04 UTC from `main`._
