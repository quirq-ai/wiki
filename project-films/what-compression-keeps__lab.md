<!-- quirq-wiki-generated repo=project-films dir=what-compression-keeps/lab -->

# project-films / what-compression-keeps/lab

Source: [what-compression-keeps/lab](https://github.com/quirq-ai/project-films/tree/main/what-compression-keeps/lab) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### bits.py

Opens a zip made by the ordinary zip program and says what every bit in it was spent on.
Classes: `Reader`, `Zip`. Functions: `code_table`, `next_symbol`, `read_deflate`,
`open_zip`.

[`what-compression-keeps/lab/bits.py`](https://github.com/quirq-ai/project-films/blob/main/what-compression-keeps/lab/bits.py) · code · 6899 bytes

### drawn.json

JSON document `drawn.json` whose top-level keys are `minutes`, `cost`, `changes`, `notes`,
`lines`, `codes`. Structured data consumed by the surrounding app or tooling.

[`what-compression-keeps/lab/drawn.json`](https://github.com/quirq-ai/project-films/blob/main/what-compression-keeps/lab/drawn.json) · code · 64592 bytes

### drawn.py

Writes drawn.json: what the film's plates and scenes draw from the lab's own files.
Functions: `stream`, `pieces`, `code`.

[`what-compression-keeps/lab/drawn.py`](https://github.com/quirq-ai/project-films/blob/main/what-compression-keeps/lab/drawn.py) · code · 3166 bytes

### night.py

The film's example: one made-up winter night at a lighthouse, as a plain text log. Runnable
as a script via `if __name__ == '__main__'`. Functions: `night`.

[`what-compression-keeps/lab/night.py`](https://github.com/quirq-ai/project-films/blob/main/what-compression-keeps/lab/night.py) · code · 1525 bytes

### out.txt

Txt file `out.txt`. This is Zip 3.0 (July 5th 2008), by Info-ZIP, with modifications by
Apple Inc. UnZip 6.00 of 20 April 2009, by Info-ZIP, with modifications by Apple Inc. Python
3.9.6.

[`what-compression-keeps/lab/out.txt`](https://github.com/quirq-ai/project-films/blob/main/what-compression-keeps/lab/out.txt) · code · 4881 bytes

### report.py

Prints what the bits in a zip of the log were spent on (bits.py reads them). Runnable as a
script via `if __name__ == '__main__'`. Functions: `after_first_minute`, `ordinary_lamp`,
`one`, `two`, `again`, `many`.

[`what-compression-keeps/lab/report.py`](https://github.com/quirq-ai/project-films/blob/main/what-compression-keeps/lab/report.py) · code · 5781 bytes

### run.sh

The lab of "What compression keeps": one made-up night at a lighthouse, zipped and then
compacted. Prints what the film shows. Made-up log, pinned dates, a scratch HOME, nothing
but programs already on this Mac. The log is the same on any machine; the sizes can vary a
little with the zip version. Shebang `#!/usr/bin/env bash`. Functions: `say`, `size`,
`bytes`, `pin`, `zipped`, `board`. Fails fast (`set -e`).

[`what-compression-keeps/lab/run.sh`](https://github.com/quirq-ai/project-films/blob/main/what-compression-keeps/lab/run.sh) · code · 4363 bytes

_Generated 2026-12-19 11:08 UTC from `main`._
