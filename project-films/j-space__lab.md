<!-- quirq-wiki-generated repo=project-films dir=j-space/lab -->

# project-films / j-space/lab

Source: [j-space/lab](https://github.com/quirq-ai/project-films/tree/main/j-space/lab) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### numbers.mjs

Prints the film's numbers from the data files behind the paper's figures. The files give
natural-log probabilities and layer indices 0 to 24; this turns them into percentages and
the paper's own 0 to 100 depth. Nothing here is measured again: it is the paper's data,
recounted.

[`j-space/lab/numbers.mjs`](https://github.com/quirq-ai/project-films/blob/main/j-space/lab/numbers.mjs) · code · 3581 bytes

### out.txt

Txt file `out.txt`. source: transformer-circuits.pub/2026/workspace (6 July 2026), data
behind the figures patching sha256 23ec44aa52b11740 1969 bytes swaps sha256 0a1a13fd8aaee185
711 bytes probe sha256 db69c27915a90e75 7269 bytes capacity sha256 0a994a5a715e3bc9 1465
bytes strength sha256 1899aea4c9378bef 386 bytes tasks sha256 68d885c52482f952 2140 bytes
sentence sha256 e92b044a891684b1 402 bytes.

[`j-space/lab/out.txt`](https://github.com/quirq-ai/project-films/blob/main/j-space/lab/out.txt) · code · 2861 bytes

### run.sh

The J-Space film's lab: every number the film shows, worked out again from the data files
behind the paper's own figures (transformer-circuits.pub/2026/workspace, 6 July 2026). It is
not a run of the model: the paper studied Claude, whose weights are not public. Shebang
`#!/usr/bin/env bash`. Functions: `get`. Fails fast (`set -e`).

[`j-space/lab/run.sh`](https://github.com/quirq-ai/project-films/blob/main/j-space/lab/run.sh) · code · 923 bytes

_Generated 2026-12-19 11:08 UTC from `main`._
