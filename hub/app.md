<!-- quirq-wiki-generated repo=hub dir=app -->

# hub / app

Source: [app](https://github.com/quirq-ai/hub/tree/main/app) in [hub](https://github.com/quirq-ai/hub).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### OPENMUSE-LICENSE

Extensionless file `OPENMUSE-LICENSE`. MIT License.

[`app/OPENMUSE-LICENSE`](https://github.com/quirq-ai/hub/blob/main/app/OPENMUSE-LICENSE) · other · 1076 bytes

### build.mjs

Build the app into dist/: app.js and app.css (esbuild), plus the files in public/. The web
service serves dist/ at /-/app/ (SPACEHUB_APP_DIR).

[`app/build.mjs`](https://github.com/quirq-ai/hub/blob/main/app/build.mjs) · code · 994 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 118.6 KB). It pins the exact dependency tree
for reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`app/package-lock.json`](https://github.com/quirq-ai/hub/blob/main/app/package-lock.json) · lockfile · 121448 bytes

### package.json

npm package manifest for `hub-app` v0.1.0. The hub's web app: open-chat's interface over
spaces and projects, served by the web service at /. Scripts: `build`, `typecheck`, `test`.

[`app/package.json`](https://github.com/quirq-ai/hub/blob/main/app/package.json) · code · 813 bytes

### tsconfig.json

TypeScript compiler configuration for this package or app (paths, JSX mode, and strictness).
Downstream `tsc` and bundlers read it to typecheck and emit.

[`app/tsconfig.json`](https://github.com/quirq-ai/hub/blob/main/app/tsconfig.json) · code · 441 bytes

_Generated 2026-12-10 21:29 UTC from `main`._
