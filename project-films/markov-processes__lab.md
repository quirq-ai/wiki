<!-- quirq-wiki-generated repo=project-films dir=markov-processes/lab -->

# project-films / markov-processes/lab

Source: [markov-processes/lab](https://github.com/quirq-ai/project-films/tree/main/markov-processes/lab) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### clicks.json

JSON document `clicks.json` whose top-level keys are `what`, `source`, `read`, `pages`,
`months`. Structured data consumed by the surrounding app or tooling.

[`markov-processes/lab/clicks.json`](https://github.com/quirq-ai/project-films/blob/main/markov-processes/lab/clicks.json) · code · 1613 bytes

### data.json

JSON document `data.json` whose top-level keys are `pages`, `clicks`,
`tiger_to_every_article`, `ahead`, `long_run`, `walker`, `back_percent`, `twenty`.
Structured data consumed by the surrounding app or tooling.

[`markov-processes/lab/data.json`](https://github.com/quirq-ai/project-films/blob/main/markov-processes/lab/data.json) · code · 10309 bytes

### fetch.py

How lab/clicks.json was made, on 16 Dec 2026.

[`markov-processes/lab/fetch.py`](https://github.com/quirq-ai/project-films/blob/main/markov-processes/lab/fetch.py) · code · 1376 bytes

### out.txt

Txt file `out.txt`. 1. One page: where readers of the tiger article went, November 2026 lion
853 44.9% leopard 484 25.5% jaguar 486 25.6% cheetah 77 4.1% in all 1900 (and 42,475 to
every article, these four included).

[`markov-processes/lab/out.txt`](https://github.com/quirq-ai/project-films/blob/main/markov-processes/lab/out.txt) · code · 5869 bytes

### run.sh

The lab of the film "The state is enough". walk.py does the sums on real clicks
(clicks.json), web.py ranks a small made-up web for frame 09. No network, only Python 3, a
scratch HOME. Shebang `#!/usr/bin/env bash`. Functions: `run`. Fails fast (`set -e`).

[`markov-processes/lab/run.sh`](https://github.com/quirq-ai/project-films/blob/main/markov-processes/lab/run.sh) · code · 602 bytes

### walk.py

The lab of the film "The state is enough". Functions: `odds`, `times`, `show`, `widest_gap`,
`two_readers`.

[`markov-processes/lab/walk.py`](https://github.com/quirq-ai/project-films/blob/main/markov-processes/lab/walk.py) · code · 7979 bytes

### web.json

JSON document `web.json` whose top-level keys are `links`, `sheet`, `pos`, `rounds`, `walk`,
`best`. Structured data consumed by the surrounding app or tooling.

[`markov-processes/lab/web.json`](https://github.com/quirq-ai/project-films/blob/main/markov-processes/lab/web.json) · code · 14538 bytes

### web.py

A small made-up web, ranked the way Page and Brin ranked the real one in 1998. Functions:
`one_round`, `settle`.

[`markov-processes/lab/web.py`](https://github.com/quirq-ai/project-films/blob/main/markov-processes/lab/web.py) · code · 4264 bytes

### web.txt

Txt file `web.txt`. 96 made-up pages, 216 links, a jump 15 times in 100 round 0: the shares
still move by 9.00e-01 in all round 1: the shares still move by 4.46e-01 in all round 2: the
shares still move by 2.21e-01 in all round 5: the shares still move by 3.11e-02 in all round
10: the shares still move by 1.59e-03 in all round 20: the shares still move by 6.56e-06 in
all round 52: the shares still move by 2.25e-13 in all the top page ha.

[`markov-processes/lab/web.txt`](https://github.com/quirq-ai/project-films/blob/main/markov-processes/lab/web.txt) · code · 491 bytes

_Generated 2026-12-25 12:45 UTC from `main`._
