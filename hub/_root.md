<!-- quirq-wiki-generated repo=hub dir=. -->

# hub / (repository root)

Source: [(repository root)](https://github.com/quirq-ai/hub/tree/main) in [hub](https://github.com/quirq-ai/hub).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .dockerignore

`.dockerignore` tells git or Docker which paths to omit. It currently lists 5 pattern(s)
including `**/node_modules`, `**/dist`, `.git`, `*.log`, `scripts`. Generated and secret
files matching these patterns are not in the clone the wiki summarizes.

[`.dockerignore`](https://github.com/quirq-ai/hub/blob/main/.dockerignore) · other · 43 bytes

### .gitattributes

Extensionless file `.gitattributes`. Written by spacetime generate; do not edit by hand.

[`.gitattributes`](https://github.com/quirq-ai/hub/blob/main/.gitattributes) · other · 119 bytes

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 3 pattern(s)
including `node_modules/`, `dist/`, `*.log`. Generated and secret files matching these
patterns are not in the clone the wiki summarizes.

[`.gitignore`](https://github.com/quirq-ai/hub/blob/main/.gitignore) · other · 26 bytes

### ARCHITECTURE.md

Markdown page “Architecture”. hub is space-hub (tag v1) cut down to one team per server.
This page says how the pieces fit, what the database holds, and what was taken out and why.

[`ARCHITECTURE.md`](https://github.com/quirq-ai/hub/blob/main/ARCHITECTURE.md) · code · 5851 bytes

### Dockerfile

Container build file `Dockerfile`. Base image `--platform=$BUILDPLATFORM`. Exposes ports
`3000`. Starts with `["hub"]`. Instructions used: `FROM`, `COPY`, `WORKDIR`, `RUN`,
`ENTRYPOINT`, `CMD`, `ENV`, `EXPOSE`.

[`Dockerfile`](https://github.com/quirq-ai/hub/blob/main/Dockerfile) · other · 5008 bytes

### LICENSE

License text (MIT License). Governs use, modification, and distribution of this repository.
Read the full file in the source tree before depending on the project in a product or
redistribution.

[`LICENSE`](https://github.com/quirq-ai/hub/blob/main/LICENSE) · other · 1065 bytes

### README.md

The project README (“hub”). One team's git hub, shared by its people and AI agents. Push
with plain git, and every connected copy gets the change within seconds.

[`README.md`](https://github.com/quirq-ai/hub/blob/main/README.md) · code · 9382 bytes

### docker-compose.yml

YAML file `docker-compose.yml`. Top-level keys: `# docker compose up -d --build plain HTTP
on`, `# Clients`, `# Admin (SQL, logs) stays inside the container`, `# docker compose exec
hub spacetime --root-dir /data logs --server http`, `services`, `volumes`. A hub server (one
team) behind a Caddy TLS front.

[`docker-compose.yml`](https://github.com/quirq-ai/hub/blob/main/docker-compose.yml) · code · 1990 bytes

_Generated 2026-12-06 14:46 UTC from `main`._
