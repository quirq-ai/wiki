<!-- quirq-wiki-generated repo=project-films dir=rosin/tools/facts -->

# project-films / rosin/tools/facts

Source: [rosin/tools/facts](https://github.com/quirq-ai/project-films/tree/main/rosin/tools/facts) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### data.mjs

Reads the saved Rosin bundle (path as arg) and prints facts about its Four Seasons data
(DE): seasons, movements, solo note counts, tempos, lengths and ranges. The app's own dashes
in movement titles are printed as [en dash] / [em dash], so this output holds none. node
tools/facts/data.mjs .src/site/assets/index-CZEuN3nf.js.

[`rosin/tools/facts/data.mjs`](https://github.com/quirq-ai/project-films/blob/main/rosin/tools/facts/data.mjs) · code · 2424 bytes

### orch.mjs

Evaluates the saved orchestra chunk's data object (path as arg) in an empty context and
prints each movement's part counts and the total. node tools/facts/orch.mjs
.src/site/assets/orchestra-DcDRw5uA.js.

[`rosin/tools/facts/orch.mjs`](https://github.com/quirq-ai/project-films/blob/main/rosin/tools/facts/orch.mjs) · code · 980 bytes

### spring.mjs

Evaluates Rosin's own fingering code (pretty bundle lines 19-81, 41000, 41026-41066) on a
Four Seasons movement and prints its first fingered events and its orchestra parts. The
movement's events are built from DE as the app's RE does (bundle lines 41021-41025). node
tools/facts/spring.mjs .src/pretty/bundle.js .src/site/assets/orchestra-DcDRw5uA.js spring-1
12.

[`rosin/tools/facts/spring.mjs`](https://github.com/quirq-ai/project-films/blob/main/rosin/tools/facts/spring.mjs) · code · 2325 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
