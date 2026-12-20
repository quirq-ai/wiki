<!-- quirq-wiki-generated repo=project-films dir=where-the-json-lives/lab -->

# project-films / where-the-json-lives/lab

Source: [where-the-json-lives/lab](https://github.com/quirq-ai/project-films/tree/main/where-the-json-lives/lab) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### ask.py

Python module `ask.py`. Functions: `timed`, `say`, `by_name`, `open_only`, `by_looking`,
`asked`, `recolour`.

[`where-the-json-lives/lab/ask.py`](https://github.com/quirq-ai/project-films/blob/main/where-the-json-lives/lab/ask.py) · code · 2800 bytes

### head.sh

The first letters of the two kinds of file, for frame 15: a record as text, and the
database's own file. The office is made again the way run.sh makes it, in a scratch folder.
Shebang `#!/bin/bash`. Functions: `show`. Fails fast (`set -e`).

[`where-the-json-lives/lab/head.sh`](https://github.com/quirq-ai/project-films/blob/main/where-the-json-lives/lab/head.sh) · code · 887 bytes

### make.py

Python module `make.py`. Functions: `rnd`, `pick`, `thing`.

[`where-the-json-lives/lab/make.py`](https://github.com/quirq-ai/project-films/blob/main/where-the-json-lives/lab/make.py) · code · 3319 bytes

### marks.json

JSON document `marks.json` whose top-level keys are `run`, `kept`, `desk`, `shelves`.
Structured data consumed by the surrounding app or tooling.

[`where-the-json-lives/lab/marks.json`](https://github.com/quirq-ai/project-films/blob/main/where-the-json-lives/lab/marks.json) · code · 2059 bytes

### marks.py

Python module `marks.py`. Runnable as a script via `if __name__ == '__main__'`.

[`where-the-json-lives/lab/marks.py`](https://github.com/quirq-ai/project-films/blob/main/where-the-json-lives/lab/marks.py) · code · 1828 bytes

### out-head.txt

Txt file `out-head.txt`. sqlite3 3.43.2 $ xxd -l 128 items/1042.json 00000000: 7b0a 2020
2274 6167 223a 2031 3034 322c {. "tag": 1042, 00000010: 0a20 2022 7768 6174 223a 2022 756d
6272 . "what": "umbr 00000020: 656c 6c61 222c 0a20 2022 636f 6c6f 7572 ella",. "colour
00000030: 223a 2022 626c 7565 222c 0a20 2022 666f ": "blue",. "fo 00000040: 756e 6422 3a20
2274 7261 6d20 3422 2c0a und": "tram 4",. 00000050: 2020 2264 6179 223a 2022 3230 3236.

[`where-the-json-lives/lab/out-head.txt`](https://github.com/quirq-ai/project-films/blob/main/where-the-json-lives/lab/out-head.txt) · code · 1155 bytes

### out-marks.txt

Txt file `out-marks.txt`. == marks.py · 200 more runs of "a file, each saves its own copy",
on a busier machine (16 cores) load average before 100.3 80.3 72.6 load average after 40.5
64.5 67.7 200 runs kept 939 to 1,549 of 2,000, median 1,118; the middle half 1,071 to 1,189;
nine in ten 1,032 to 1,331 kept fewer than 1,200: 155 of 200 nearest to 1,008: run 117, kept
1,008; desk 467, shelves 541 all: 939 1003 1006 1008 1018 1019 1024 1025 1027.

[`where-the-json-lives/lab/out-marks.txt`](https://github.com/quirq-ai/project-films/blob/main/where-the-json-lives/lab/out-marks.txt) · code · 1377 bytes

### out-server.txt

Txt file `out-server.txt`. == the server PostgreSQL 15.3 20000 records.

[`where-the-json-lives/lab/out-server.txt`](https://github.com/quirq-ai/project-films/blob/main/where-the-json-lives/lab/out-server.txt) · code · 1430 bytes

### out.txt

Txt file `out.txt`. == 0 · the tools macOS 15.4.1, Apple M4 Max, internal SSD; other work
was running beside it sqlite3 3.43.2 (macOS's own), Python 3.13.0 with SQLite 3.47.0 for the
timings times are the median of 15 runs, with the fastest and the slowest beside it.

[`where-the-json-lives/lab/out.txt`](https://github.com/quirq-ai/project-films/blob/main/where-the-json-lives/lab/out.txt) · code · 7168 bytes

### race.py

Python module `race.py`. Runnable as a script via `if __name__ == '__main__'`. Functions:
`read`, `save_beside`, `db`, `file_copy`, `file_over`, `file_lock`, `db_copy`, `db_told`,
and 4 more.

[`where-the-json-lives/lab/race.py`](https://github.com/quirq-ai/project-films/blob/main/where-the-json-lives/lab/race.py) · code · 5634 bytes

### run.sh

One made-up lost property office, kept two ways and asked two questions: a folder of 20,000
JSON files, and one SQLite database with the same 20,000 records. Shebang `#!/bin/bash`.
Functions: `sqlite3`, `jq`, `step`, `show`, `fullscan`. Fails fast (`set -e`).

[`where-the-json-lives/lab/run.sh`](https://github.com/quirq-ai/project-films/blob/main/where-the-json-lives/lab/run.sh) · code · 5375 bytes

### server.sh

The same two lessons on a database that runs as a server: PostgreSQL, from the image that
was already on this Mac (never pulled), in a throwaway container with no network. Shebang
`#!/bin/bash`. Functions: `clean`, `pg`. Fails fast (`set -e`).

[`where-the-json-lives/lab/server.sh`](https://github.com/quirq-ai/project-films/blob/main/where-the-json-lives/lab/server.sh) · code · 3478 bytes

### wait.py

Python module `wait.py`. Functions: `office`, `in_db`, `hundred`, `in_file`, `timed`.

[`where-the-json-lives/lab/wait.py`](https://github.com/quirq-ai/project-films/blob/main/where-the-json-lives/lab/wait.py) · code · 3084 bytes

_Generated 2026-12-20 11:20 UTC from `main`._
