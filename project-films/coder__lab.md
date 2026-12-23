<!-- quirq-wiki-generated repo=project-films dir=coder/lab -->

# project-films / coder/lab

Source: [coder/lab](https://github.com/quirq-ai/project-films/tree/main/coder/lab) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### out.txt

Txt file `out.txt`. coder v2.40.2, postgres 15.3 Coder's tables: 127.

[`coder/lab/out.txt`](https://github.com/quirq-ai/project-films/blob/main/coder/lab/out.txt) · code · 3316 bytes

### queries.py

Reads Coder's own named queries out of its .sql files and prints SQL that stores them in
lab.q, so the lab runs Coder's text and not a copy typed by hand.

[`coder/lab/queries.py`](https://github.com/quirq-ai/project-films/blob/main/coder/lab/queries.py) · code · 1683 bytes

### run.sh

The Coder film's lab: one workspace, my-ws, from the press of the button to the stop in the
evening, on Coder's own table definitions and its own queries in a plain Postgres. Shebang
`#!/usr/bin/env bash`. Functions: `q`, `say`. Fails fast (`set -e`).

[`coder/lab/run.sh`](https://github.com/quirq-ai/project-films/blob/main/coder/lab/run.sh) · code · 10366 bytes

### setup.sql

Sql file `setup.sql`. -- What the lab adds around Coder's tables: a place for Coder's query
texts, a clock we can set, -- a few helpers that run those texts, and made-up parents (one
organisation, one person, one template). CREATE SCHEMA lab; CREATE TABLE lab.q (name text
PRIMARY KEY, body text NOT NULL, params text[] NOT NULL); CREATE FUNCTION lab.q(n text)
RETURNS text LANGUAGE sql STABLE AS $$ SELECT body FROM lab.q WHERE name = n $$.

[`coder/lab/setup.sql`](https://github.com/quirq-ai/project-films/blob/main/coder/lab/setup.sql) · code · 4017 bytes

_Generated 2026-12-23 12:48 UTC from `main`._
