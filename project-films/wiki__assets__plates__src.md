<!-- quirq-wiki-generated repo=project-films dir=wiki/assets/plates/src -->

# project-films / wiki/assets/plates/src

Source: [wiki/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/wiki/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### build.mjs

build: THE SITE. From a snapshot commit to wiki.quirq.dev. Left, the bot's commit on main
(33aaa76, 9 Dec 2026 19:32 UTC). Middle, the Vercel build (vercel.json:3-6): npm ci, then
npm run build, which is astro build && pagefind --site dist (package.json:11): Astro writes
every article as static HTML (astro.config.mjs:11, output 'static'), Pagefind writes a
static search index.

[`wiki/assets/plates/src/build.mjs`](https://github.com/quirq-ai/project-films/blob/main/wiki/assets/plates/src/build.mjs) · code · 5856 bytes

### daily.mjs

daily: THE DAILY RUN. .github/workflows/wiki-sync.yml as a plate. Left, its three triggers
(lines 13-35): the schedule, cron "0 6 * * *", which the file calls the "daily safety net"
(line 5); repository_dispatch quirq-wiki-sync, sent by a source repository on push through
reusable-notify-wiki.yml; workflow_dispatch, by hand. Right, the one job, generate, and its
six steps (lines 46-110).

[`wiki/assets/plates/src/daily.mjs`](https://github.com/quirq-ai/project-films/blob/main/wiki/assets/plates/src/daily.mjs) · code · 5475 bytes

### discover.mjs

discover: FINDING THE REPOSITORIES. quirq_wiki/github_api.py:80-125 and fetch.py as a plate.
Left, the one request: GET /orgs/quirq-ai/repos with type=all, 100 a page, by full name (not
the search API, which omits forks). Middle, the three filters: private repositories,
archived ones, and the wiki itself (constants.py:13-14). Out come the 57 of 9 Dec 2026,
forks included.

[`wiki/assets/plates/src/discover.mjs`](https://github.com/quirq-ai/project-films/blob/main/wiki/assets/plates/src/discover.mjs) · code · 4829 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`wiki/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/wiki/assets/plates/src/example.mjs) · code · 2455 bytes

### growth.mjs

growth: REPOSITORIES IN EACH SNAPSHOT. The repository count of every bot snapshot, read from
.quirq-wiki-manifest.json at each of the 66 "[wiki-bot] regenerate org wiki snapshot"
commits (FACTS.md): 12 on 3 Oct 2026 to 57 on 9 Dec 2026. One thin rule per snapshot day
(the two days without one, 12 Nov and 1 Dec, stay empty) and the count as a step line. The
chart sits in the right half of the sheet; FIG.

[`wiki/assets/plates/src/growth.mjs`](https://github.com/quirq-ai/project-films/blob/main/wiki/assets/plates/src/growth.mjs) · code · 4522 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`wiki/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/wiki/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`wiki/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/wiki/assets/plates/src/lib.mjs) · code · 9082 bytes

### pages.mjs

pages: ONE FOLDER, ONE PAGE. quirq_wiki/scan.py, layout.py, render.py and summarize.py as a
plate, on the real galileo repository (snapshot 10b5507). Left, its seven folders and the
page each becomes (encode_folder: "/" becomes "__"), with the 24 skipped directory names.
Middle, the page for src (galileo/src.md): the marker, the title, the source link, and the
four files, each a heading, a few lines and a link line.

[`wiki/assets/plates/src/pages.mjs`](https://github.com/quirq-ai/project-films/blob/main/wiki/assets/plates/src/pages.mjs) · code · 5348 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
