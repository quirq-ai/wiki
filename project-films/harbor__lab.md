<!-- quirq-wiki-generated repo=project-films dir=harbor/lab -->

# project-films / harbor/lab

Source: [harbor/lab](https://github.com/quirq-ai/project-films/tree/main/harbor/lab) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### model.py

A model of Harbor's two records of one image: files on a disk, rows in a database. Runnable
as a script via `if __name__ == '__main__'`. Functions: `sql`, `rows`, `quota`, `blob_dir`,
`put`, `store`, `link`, `disk`, and 11 more.

[`harbor/lab/model.py`](https://github.com/quirq-ai/project-films/blob/main/harbor/lab/model.py) · code · 15407 bytes

### out.txt

Txt file `out.txt`. == 0. What ran, and when 16 Dec 2026, 02:20 UTC docker 28.0.1, engine
28.0.4 (linux/arm64) a model: Harbor v2.16.0's tables, SQL and path rules, copied from its
source; Harbor itself did not run.

[`harbor/lab/out.txt`](https://github.com/quirq-ai/project-films/blob/main/harbor/lab/out.txt) · code · 4859 bytes

### run.sh

The Harbor film's lab: every size and count the film shows comes from this run. Harbor is
not on this Mac and this film downloads no programs, so this is a model, not Harbor: one
real image, a real folder, a real PostgreSQL, and Harbor's own tables, SQL and path rules.
It needs a Docker engine that is already running, and two public images that are already
here.

[`harbor/lab/run.sh`](https://github.com/quirq-ai/project-films/blob/main/harbor/lab/run.sh) · code · 2829 bytes

### tables.sql

Sql file `tables.sql`. -- Harbor's own tables, as they stand at v2.16.0 (e69b1bfa), copied
from its migration files -- in make/migrations/postgresql/. Only the tables and columns this
model touches are here, -- and columns that later files added or renamed are written in
their final form.

[`harbor/lab/tables.sql`](https://github.com/quirq-ai/project-films/blob/main/harbor/lab/tables.sql) · code · 3161 bytes

_Generated 2026-12-21 13:40 UTC from `main`._
