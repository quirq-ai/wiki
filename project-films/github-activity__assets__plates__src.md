<!-- quirq-wiki-generated repo=project-films dir=github-activity/assets/plates/src -->

# project-films / github-activity/assets/plates/src

Source: [github-activity/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/github-activity/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### cache.mjs

cache: FIVE MINUTES. One refresh (22 requests on 10 Dec 2026: 13 GraphQL, 9 REST) lands in
Next's cache (`"use cache"`), and `cacheLife({ stale: 60, revalidate: 300, expire: 3600 })`
(src/lib/github.ts:359-360) decides how long it is served: a five-minute dial, with the
minute browsers may reuse their copy and the hour after which an idle entry expires.

[`github-activity/assets/plates/src/cache.mjs`](https://github.com/quirq-ai/project-films/blob/main/github-activity/assets/plates/src/cache.mjs) · code · 5347 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`github-activity/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/github-activity/assets/plates/src/example.mjs) · code · 2455 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`github-activity/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/github-activity/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`github-activity/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/github-activity/assets/plates/src/lib.mjs) · code · 9082 bytes

### public.mjs

public: PUBLIC ONLY. How private repositories are kept out (README:12-14): the GraphQL query
asks only for `privacy: PUBLIC` (src/lib/github.ts:144), the server checks again with
`!r.isPrivate` and the owner (github.ts:196, "Belt and braces"), events are kept only when
their repo is in that public set (github.ts:387), and a repo page outside the set calls
notFound() ([owner]/[repo]/page.tsx:30-32). The squares are a diagram, not a count.

[`github-activity/assets/plates/src/public.mjs`](https://github.com/quirq-ai/project-films/blob/main/github-activity/assets/plates/src/public.mjs) · code · 4965 bytes

### sources.mjs

sources: ON THE SERVER. Where every number on the page comes from (src/lib/github.ts):
GitHub's GraphQL and REST APIs on the left, the Next.js server in the middle (the only place
the token lives, `import "server-only"`), the page on the right, which gets HTML and no
token.

[`github-activity/assets/plates/src/sources.mjs`](https://github.com/quirq-ai/project-films/blob/main/github-activity/assets/plates/src/sources.mjs) · code · 4990 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
