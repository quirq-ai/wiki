<!-- quirq-wiki-generated repo=hub dir=app/src/shell -->

# hub / app/src/shell

Source: [app/src/shell](https://github.com/quirq-ai/hub/tree/main/app/src/shell) in [hub](https://github.com/quirq-ai/hub).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### path-bar.tsx

type Option = { key: string; label: string; href: string; kind: "project" | "folder" |
"file" }; type Segment = { key: string; label: string; href: string; kind: "project" |
"folder"; current: boolean; load: () => Promise } Notable exports: `PathBar`.

[`app/src/shell/path-bar.tsx`](https://github.com/quirq-ai/hub/blob/main/app/src/shell/path-bar.tsx) · code · 8515 bytes

### search.tsx

type Result = { key: string; kind: "project" | "file"; label: string; detail: string; href:
string } Notable exports: `SearchPalette`.

[`app/src/shell/search.tsx`](https://github.com/quirq-ai/hub/blob/main/app/src/shell/search.tsx) · code · 4409 bytes

### shell.tsx

/** A thin bar across the top while the reader waits for something to load.

[`app/src/shell/shell.tsx`](https://github.com/quirq-ai/hub/blob/main/app/src/shell/shell.tsx) · code · 15561 bytes

_Generated 2026-12-07 17:40 UTC from `main`._
