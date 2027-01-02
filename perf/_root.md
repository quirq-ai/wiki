<!-- quirq-wiki-generated repo=perf dir=. -->

# perf / (repository root)

Source: [(repository root)](https://github.com/quirq-ai/perf/tree/main) in [perf](https://github.com/quirq-ai/perf).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 7 pattern(s)
including `__pycache__/`, `*.pyc`, `*.egg-info/`, `build/`, `dist/`, `.venv/`, `.qq/`.
Generated and secret files matching these patterns are not in the clone the wiki summarizes.

[`.gitignore`](https://github.com/quirq-ai/perf/blob/main/.gitignore) · other · 56 bytes

### AGENTS.md

The agent/workspace instructions (“Agent guide”). How an agent changes this repo safely.
Read README.md first.

[`AGENTS.md`](https://github.com/quirq-ai/perf/blob/main/AGENTS.md) · code · 1064 bytes

### LICENSE

License text (Apache License). Governs use, modification, and distribution of this
repository. Read the full file in the source tree before depending on the project in a
product or redistribution.

[`LICENSE`](https://github.com/quirq-ai/perf/blob/main/LICENSE) · other · 11358 bytes

### README.md

The project README (“perf”). Part of quirq infra ("qq"), quirq-ai's CI/CD system for repos
in any language. This repo records performance on every post-submit commit, so v1 can alert
on regressions and v2 can bisect them.

[`README.md`](https://github.com/quirq-ai/perf/blob/main/README.md) · code · 10332 bytes

### pins.toml

TOML config `pins.toml`. Other qq repos this one reads, by pinned commit (never copied).
Policy comes from infra-config. TODO(expert): let rollers move these pins. Sections: `infra-
config`.

[`pins.toml`](https://github.com/quirq-ai/perf/blob/main/pins.toml) · code · 330 bytes

### pyproject.toml

TOML config `pyproject.toml`. Sections: `build-system`, `project`, `project.optional-
dependencies`, `project.scripts`, `tool.setuptools.dynamic`,
`tool.setuptools.packages.find`, `tool.pytest.ini_options`. Python project metadata and tool
configuration.

[`pyproject.toml`](https://github.com/quirq-ai/perf/blob/main/pyproject.toml) · code · 1374 bytes

_Generated 2027-01-02 12:42 UTC from `main`._
