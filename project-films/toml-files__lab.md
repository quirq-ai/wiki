<!-- quirq-wiki-generated repo=project-films dir=toml-files/lab -->

# project-films / toml-files/lab

Source: [toml-files/lab](https://github.com/quirq-ai/project-films/tree/main/toml-files/lab) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### lock.sb

Sb file `lock.sb`. ; The lock every program in this lab runs in: no network, and nothing
under /Users but the lab's own folders. (version 1) (allow default) (deny network*) (deny
file-read-data (subpath "/Users")) (deny file-write* (subpath "/Users")) (allow file-read-
data (subpath (param "SCRATCH")) (subpath (param "LAB"))) (allow file-write* (subpath (param
"SCRATCH"))).

[`toml-files/lab/lock.sb`](https://github.com/quirq-ai/project-films/blob/main/toml-files/lab/lock.sb) · code · 356 bytes

### names.py

Run Black once and write down every name its options look up in the settings it was given.
Functions: `lookup`.

[`toml-files/lab/names.py`](https://github.com/quirq-ai/project-films/blob/main/toml-files/lab/names.py) · code · 1286 bytes

### out.txt

Txt file `out.txt`. LOCAL RUN. Programs already on this Mac, each in an empty folder, with
no network and a made-up home. black 24.8.0 isort 5.13.2 mypy 1.11.2 pylint 2.16.2 pytest
7.4.4 yapf 0.40.2 autopep8 2.0.4 pydocstyle 6.3.0 coverage 7.2.3 uv 0.6.14.

[`toml-files/lab/out.txt`](https://github.com/quirq-ai/project-films/blob/main/toml-files/lab/out.txt) · code · 8198 bytes

### pyproject.toml

TOML config `pyproject.toml`. Sections: `project`, `tool.balck`. Python project metadata and
tool configuration.

[`toml-files/lab/pyproject.toml`](https://github.com/quirq-ai/project-films/blob/main/toml-files/lab/pyproject.toml) · code · 71 bytes

### run.py

The whole lab, in one run. It prints what lab/out.txt holds. Functions: `fresh`, `run`,
`clean`, `lines`, `longest`, `heading`, `show`, `asked`, and 2 more. Contains tests.

[`toml-files/lab/run.py`](https://github.com/quirq-ai/project-films/blob/main/toml-files/lab/run.py) · code · 11832 bytes

### week.py

Python module `week.py`.

[`toml-files/lab/week.py`](https://github.com/quirq-ai/project-films/blob/main/toml-files/lab/week.py) · code · 86 bytes

_Generated 2026-12-22 13:04 UTC from `main`._
