<!-- quirq-wiki-generated repo=project-films dir=vercel-activity/assets/plates/src -->

# project-films / vercel-activity/assets/plates/src

Source: [vercel-activity/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/vercel-activity/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### account.mjs

account: FIVE IN, THREE OUT. The LOCAL RUN's made-up account as the stand-in API serves it
(five projects, FACTS.md "The local run"), and the scratch copy's workspace.json (three
made-up repos). The code keeps a project only if it is linked to GitHub and its org/repo is
in that list (activity.ts:134-138): example-site, example-app and example-docs match;
example-blog's repo is not listed; example-sandbox has no Git link.

[`vercel-activity/assets/plates/src/account.mjs`](https://github.com/quirq-ai/project-films/blob/main/vercel-activity/assets/plates/src/account.mjs) · code · 4269 bytes

### check.mjs

check: ONE MORE YES. How a deploy's commit message reaches the page (activity.ts:159-175,
250-265, 280). The sha and the branch always pass; the message waits on one question: is the
repo public? The server asks GitHub's REST API for the repo with no token (only Accept and
User-Agent headers).

[`vercel-activity/assets/plates/src/check.mjs`](https://github.com/quirq-ai/project-films/blob/main/vercel-activity/assets/plates/src/check.mjs) · code · 5627 bytes

### gate.mjs

gate: THE GATE. The film's one idea in a picture. Left, the Vercel account as a locked
cabinet: its drawers are what an account holds (projects, deploys and domains, README:3-5,
30-32; the rest are what README:34-35 says is never shown). Middle, the two short lists as
two walls with one opening each: 1 decides which projects (workspace.json, README:7-9,
activity.ts:134-138), 2 which fields (the allowlisted shapes, activity.ts:5-19).

[`vercel-activity/assets/plates/src/gate.mjs`](https://github.com/quirq-ai/project-films/blob/main/vercel-activity/assets/plates/src/gate.mjs) · code · 5430 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`vercel-activity/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/vercel-activity/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`vercel-activity/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/vercel-activity/assets/plates/src/lib.mjs) · code · 9082 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
