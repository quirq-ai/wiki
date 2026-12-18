<!-- quirq-wiki-generated repo=minutes dir=. -->

# minutes / (repository root)

Source: [(repository root)](https://github.com/quirq-ai/minutes/tree/main) in [minutes](https://github.com/quirq-ai/minutes).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .dockerignore

`.dockerignore` tells git or Docker which paths to omit. It currently lists 4 pattern(s)
including `*`, `!requirements*.txt`, `!minutes`, `**/__pycache__`. Generated and secret
files matching these patterns are not in the clone the wiki summarizes.

[`.dockerignore`](https://github.com/quirq-ai/minutes/blob/main/.dockerignore) · other · 110 bytes

### .gitattributes

Extensionless file `.gitattributes`. text=auto *.cmd text eol=crlf *.command text eol=lf.

[`.gitattributes`](https://github.com/quirq-ai/minutes/blob/main/.gitattributes) · other · 54 bytes

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 3 pattern(s)
including `.venv*/`, `data/`, `__pycache__/`. Generated and secret files matching these
patterns are not in the clone the wiki summarizes.

[`.gitignore`](https://github.com/quirq-ai/minutes/blob/main/.gitignore) · other · 27 bytes

### Dockerfile

Container build file `Dockerfile`. Base image `python:3.12-slim`. Exposes ports `3000`.
Starts with `["sh", "-c", "mkdir -p $MINUTES_DATA && chown app:app $MINUTES_DATA && exec
setpriv --reuid=app --regid=app --clear-groups --no-new-privs python -m minutes --port
3000"]`. Instructions used: `FROM`, `RUN`, `WORKDIR`, `COPY`, `ENV`, `EXPOSE`, `CMD`.

[`Dockerfile`](https://github.com/quirq-ai/minutes/blob/main/Dockerfile) · other · 826 bytes

### LICENSE

License text (MIT License). Governs use, modification, and distribution of this repository.
Read the full file in the source tree before depending on the project in a product or
redistribution.

[`LICENSE`](https://github.com/quirq-ai/minutes/blob/main/LICENSE) · other · 1062 bytes

### Minutes.cmd

Cmd file `Minutes.cmd`. @echo off setlocal title Minutes cd /d "%~dp0" set
"PYTHON=.venv\Scripts\python.exe" if exist "%PYTHON%" goto packages.

[`Minutes.cmd`](https://github.com/quirq-ai/minutes/blob/main/Minutes.cmd) · code · 1534 bytes

### Minutes.command

Command file `Minutes.command`. cd "$(dirname "$0")" || exit 1 python=.venv-unix/bin/python.

[`Minutes.command`](https://github.com/quirq-ai/minutes/blob/main/Minutes.command) · code · 1506 bytes

### README.md

The project README (“Minutes”). Records your meetings and writes down what was said, on your
own computer. By [quirq](https://quirq.ai).

[`README.md`](https://github.com/quirq-ai/minutes/blob/main/README.md) · code · 10322 bytes

### THIRD_PARTY_NOTICES.md

Markdown page “Third-party notices”. Minutes itself is MIT licensed. These parts come from
others.

[`THIRD_PARTY_NOTICES.md`](https://github.com/quirq-ai/minutes/blob/main/THIRD_PARTY_NOTICES.md) · code · 1682 bytes

### requirements-server.txt

Txt file `requirements-server.txt`. pyjwt[crypto]>=2.10,<3.

[`requirements-server.txt`](https://github.com/quirq-ai/minutes/blob/main/requirements-server.txt) · code · 23 bytes

### requirements-transcripts.txt

Txt file `requirements-transcripts.txt`. faster-whisper>=1.2,<2.

[`requirements-transcripts.txt`](https://github.com/quirq-ai/minutes/blob/main/requirements-transcripts.txt) · code · 23 bytes

### requirements.txt

Txt file `requirements.txt`. starlette>=0.45,=0.34,=14,=2,<3.

[`requirements.txt`](https://github.com/quirq-ai/minutes/blob/main/requirements.txt) · code · 59 bytes

_Generated 2026-12-18 11:41 UTC from `main`._
