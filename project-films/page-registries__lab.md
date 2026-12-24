<!-- quirq-wiki-generated repo=project-films dir=page-registries/lab -->

# project-films / page-registries/lab

Source: [page-registries/lab](https://github.com/quirq-ai/project-films/tree/main/page-registries/lab) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### lookup.py

Python module `lookup.py`. Runnable as a script via `if __name__ == '__main__'`. Classes:
`Table`. Functions: `text`, `layer`, `drawings`, `says`, `kind`.

[`page-registries/lab/lookup.py`](https://github.com/quirq-ai/project-films/blob/main/page-registries/lab/lookup.py) · code · 8840 bytes

### out.txt

Txt file `out.txt`. 1. THE TABLE: labels that have a drawing of their own v6.0.0: 157 labels
v6.1.0: 156 labels added : ['man_made_ceremonial_gate'] removed: ['railway_crossing',
'railway_level_crossing'] rows with the word gate in them: {'barrier_gate': 'gate.svg',
'barrier_kissing_gate': 'kissing_gate.svg', 'barrier_lift_gate': 'lift_gate.svg',
'barrier_swing_gate': 'lift_gate.svg', 'historic_city_gate': 'city_gate.svg'}.

[`page-registries/lab/out.txt`](https://github.com/quirq-ai/project-films/blob/main/page-registries/lab/out.txt) · code · 4113 bytes

### page.mjs

A small page of our own, in real Chrome, with nothing from the network: it gets the shore's
records as a list and the map's table (label -> drawing), and draws what the table allows.
Then it breaks the rules one at a time. node page.mjs [picture.png].

[`page-registries/lab/page.mjs`](https://github.com/quirq-ai/project-films/blob/main/page-registries/lab/page.mjs) · code · 6001 bytes

### pictures.mjs

The two pictures of our own page that the film shows (frame 07), taken in real Chrome with
nothing from the network. Same page and same rules as page.mjs; here the buildings on the
shore come too, with their real outlines, so that the place can be recognised. The sea and
the road are only the page's background. Then one more record arrives, which brings a
drawing of its own.

[`page-registries/lab/pictures.mjs`](https://github.com/quirq-ai/project-films/blob/main/page-registries/lab/pictures.mjs) · code · 5332 bytes

### run.sh

The whole lab: the map's own lookup on real records, then our own small page in Chrome, then
the two pictures of that page which the film shows. No network. Output goes to out.txt, with
the path of this folder cut. Shebang `#!/bin/bash`.

[`page-registries/lab/run.sh`](https://github.com/quirq-ai/project-films/blob/main/page-registries/lab/run.sh) · code · 391 bytes

_Generated 2026-12-24 12:53 UTC from `main`._
