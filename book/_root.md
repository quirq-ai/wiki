<!-- quirq-wiki-generated repo=book dir=. -->

# book / (repository root)

Source: [(repository root)](https://github.com/quirq-ai/book/tree/main) in [book](https://github.com/quirq-ai/book).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .dockerignore

`.dockerignore` tells git or Docker which paths to omit. It currently lists 9 pattern(s)
including `.git`, `data`, `test`, `node_modules`, `.test-tmp`, `.deploy-*`, `.env*`,
`config/agent-token`, and 1 more. Generated and secret files matching these patterns are not
in the clone the wiki summarizes.

[`.dockerignore`](https://github.com/quirq-ai/book/blob/main/.dockerignore) · other · 102 bytes

### .gitattributes

Extensionless file `.gitattributes`. text=auto eol=lf *.png binary *.woff2 binary.

[`.gitattributes`](https://github.com/quirq-ai/book/blob/main/.gitattributes) · other · 47 bytes

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 13 pattern(s)
including `node_modules/`, `data/`, `config/booking.json`, `config/agent-token`, `.test-
tmp/`, `.deploy-*`, `.env*`, `config/service-account*.json`, and 5 more. Generated and
secret files matching these patterns are not in the clone the wiki summarizes.

[`.gitignore`](https://github.com/quirq-ai/book/blob/main/.gitignore) · other · 173 bytes

### Dockerfile

Container build file `Dockerfile`. Base image `${BASE_IMAGE}`. Exposes ports `3000`. Starts
with `["node", "src/server.js"]`. Instructions used: `FROM`, `WORKDIR`, `COPY`, `ENV`,
`RUN`, `EXPOSE`, `CMD`.

[`Dockerfile`](https://github.com/quirq-ai/book/blob/main/Dockerfile) · other · 728 bytes

### LICENSE

License text (MIT License). Governs use, modification, and distribution of this repository.
Read the full file in the source tree before depending on the project in a product or
redistribution.

[`LICENSE`](https://github.com/quirq-ai/book/blob/main/LICENSE) · other · 1062 bytes

### README.md

The project README (“Book”). Self-hosted booking for people and agents, by Quirq.

[`README.md`](https://github.com/quirq-ai/book/blob/main/README.md) · code · 7921 bytes

### THIRD_PARTY_NOTICES.md

Markdown page “Third-party notices”. public/fonts/Inter-roman.var.woff2 is Inter by the
Inter Project Authors, distributed under the SIL Open Font License 1.1. Its complete license
and copyright notice are in [public/fonts/LICENSE.txt](public/fonts/LICENSE.txt).

[`THIRD_PARTY_NOTICES.md`](https://github.com/quirq-ai/book/blob/main/THIRD_PARTY_NOTICES.md) · code · 540 bytes

### package.json

npm package manifest for `@quirq-ai/book` v0.1.0. Self-hosted booking for people and agents,
with month and week calendars and a dependency-free scheduling API. Scripts: `start`,
`test`.

[`package.json`](https://github.com/quirq-ai/book/blob/main/package.json) · code · 578 bytes

_Generated 2026-12-03 05:45 UTC from `main`._
