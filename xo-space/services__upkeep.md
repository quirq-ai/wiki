<!-- quirq-wiki-generated repo=xo-space dir=services/upkeep -->

# xo-space / services/upkeep

Source: [services/upkeep](https://github.com/quirq-ai/xo-space/tree/main/services/upkeep) in [xo-space](https://github.com/quirq-ai/xo-space).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### __init__.py

Keeps XO's own logs under the state root in the shape this version writes.

[`services/upkeep/__init__.py`](https://github.com/quirq-ai/xo-space/blob/main/services/upkeep/__init__.py) · code · 361 bytes

### job.py

The silent daily check: Doctor's cheap look first, the repair process only when Doctor says
it's needed. Functions: `enabled`, `tick`, `run`.

[`services/upkeep/job.py`](https://github.com/quirq-ai/xo-space/blob/main/services/upkeep/job.py) · code · 2159 bytes

### repair.py

Put logs back in shape, one file at a time, in a process of its own (`python -m
services.upkeep.repair`). Runnable as a script via `if __name__ == '__main__'`. Classes:
`Stop`, `Pace`, `Repair`. Functions: `running_turns`, `splitters`, `record`, `run_once`,
`main`.

[`services/upkeep/repair.py`](https://github.com/quirq-ai/xo-space/blob/main/services/upkeep/repair.py) · code · 19003 bytes

_Generated 2026-12-09 19:32 UTC from `main`._
