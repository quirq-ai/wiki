<!-- quirq-wiki-generated repo=project-films dir=github-activity/src/scenes -->

# project-films / github-activity/src/scenes

Source: [github-activity/src/scenes](https://github.com/quirq-ai/project-films/tree/main/github-activity/src/scenes) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### 01-one-page.mjs

01 · One page. The hook: the dashboard of a LOCAL RUN (the unchanged code, reading public
GitHub data fetched without a token on 10 Dec 2026, 21:38 UTC; FACTS.md, "The local runs"),
cropped to its header, stats, chart and feed. The camera opens tight on the 190 and eases
back while PUBLIC REPOS counts up to the page's 65; boxes land on "ninety" (the 190) and on
"sixty-five" (Active repos of 65). The boxes ride inside the camera wrapper.

[`github-activity/src/scenes/01-one-page.mjs`](https://github.com/quirq-ai/project-films/blob/main/github-activity/src/scenes/01-one-page.mjs) · code · 3460 bytes

### 02-this-is-github-activity.mjs

02 · This is GitHub activity. The dashboard from 01 sinks to a blurred ghost; the name draws
its outline on "GitHub" and fills (there is no logo file, so the name is typeset); the
README's own list sits under it on "dashboard" (README:3-5); the two owners the page reads
by default (src/lib/github.ts:5) arrive on "quirq's", with their public repositories on 10
Dec 2026, 21:38 UTC: 59 and 6, the 65 of 01 (FACTS.md).

[`github-activity/src/scenes/02-this-is-github-activity.mjs`](https://github.com/quirq-ai/project-films/blob/main/github-activity/src/scenes/02-this-is-github-activity.mjs) · code · 4328 bytes

### 04-commits-per-week.mjs

04 · Commits per week. The chart card of the local run (public data of 10 Dec 2026). A
bracket spans the twelve weeks on "twelve" (1,684 commits in all, FACTS.md); a box finds the
page's own subtitle on "default"; the last bar, full accent where the others are at 70%
(src/components/weekly-chart.tsx:45-52), is ringed on "seven" with its count, 190. Provides
a default export as the module's public entry.

[`github-activity/src/scenes/04-commits-per-week.mjs`](https://github.com/quirq-ai/project-films/blob/main/github-activity/src/scenes/04-commits-per-week.mjs) · code · 2980 bytes

### 05-live-activity.mjs

05 · Live activity. The feed beside the chart, close up: its header and the two newest of
its 60 events (FEED_LIMIT, src/lib/github.ts:12,388-391), as the local run showed them
(public events of 10 Dec 2026; the merge happened at 16:40 UTC, "5h ago" when captured). The
four parts of an event are ringed on the words that name them: who, what, which repository
(its name wraps onto a second line) and when.

[`github-activity/src/scenes/05-live-activity.mjs`](https://github.com/quirq-ai/project-films/blob/main/github-activity/src/scenes/05-live-activity.mjs) · code · 4003 bytes

### 06-a-card-per-repository.mjs

06 · A card per repository. The list under the chart (local run, public data of 10 Dec
2026), its first two rows only: further down, CI and releases were not fetched for the local
stand-in, so those cards are not shown (FACTS.md, "The local runs").

[`github-activity/src/scenes/06-a-card-per-repository.mjs`](https://github.com/quirq-ai/project-films/blob/main/github-activity/src/scenes/06-a-card-per-repository.mjs) · code · 5332 bytes

### 07-a-page-per-repository.mjs

07 · A page per repository. A card links to /owner/name (src/components/repo-list.tsx:68);
the local run's page for quirq-ai/space-hub (public data of 10 Dec 2026), in two crops: its
head and numbers above, its latest commits and open pull requests below
(src/app/[owner]/[repo]/page.tsx; 20 of each at most, src/lib/github.ts:430,434). Rings on
"own" (the title), "commits" and "pull".

[`github-activity/src/scenes/07-a-page-per-repository.mjs`](https://github.com/quirq-ai/project-films/blob/main/github-activity/src/scenes/07-a-page-per-repository.mjs) · code · 3329 bytes

### 09-on-the-server.mjs

09 · On the server (night). The sources plate: GitHub's GraphQL and REST APIs, the server,
the page. The server outline takes the accent on "server", the token on "token" (with the
lock mark); then the requests draw on as they are named: repositories, weekly commits (with
the search counts just after), events, and the titles. Counts are one refresh with the 65
repos of 10 Dec 2026 (FACTS.md, "How it gathers").

[`github-activity/src/scenes/09-on-the-server.mjs`](https://github.com/quirq-ai/project-films/blob/main/github-activity/src/scenes/09-on-the-server.mjs) · code · 2167 bytes

### 10-five-minutes.mjs

10 · Five minutes (night). The cache plate: one refresh of 22 requests (10 Dec 2026) on
"Twenty-two", the cache on "cached", the five-minute sweep in the accent on "five", and the
refresh behind the next visit on "refreshes". The minute browsers may reuse their copy and
the idle hour are the plate's own details (cacheLife, src/lib/github.ts:360). Provides a
default export as the module's public entry.

[`github-activity/src/scenes/10-five-minutes.mjs`](https://github.com/quirq-ai/project-films/blob/main/github-activity/src/scenes/10-five-minutes.mjs) · code · 2148 bytes

### 11-public-only.mjs

11 · Public only (night). The public plate: the query's `privacy: PUBLIC` gate draws on
"public", the server's second check on "twice" (events through their own check just after),
the route for any other repo on "pages", and the real not-found page of the local run (a
repo name outside the public list, 10 Dec 2026) comes up on "not found". Provides a default
export as the module's public entry.

[`github-activity/src/scenes/11-public-only.mjs`](https://github.com/quirq-ai/project-films/blob/main/github-activity/src/scenes/11-public-only.mjs) · code · 2385 bytes

### 12-no-token.mjs

12 · No token (night). The same code built and run with no GITHUB_TOKEN at all (local run,
10 Dec 2026, 21:46 UTC): it still renders, every count at 0 and "0 public", with the page's
own alert (src/app/page.tsx:16-20; the message is src/lib/github.ts:106).

[`github-activity/src/scenes/12-no-token.mjs`](https://github.com/quirq-ai/project-films/blob/main/github-activity/src/scenes/12-no-token.mjs) · code · 2919 bytes

### 13-close.mjs

13 · Close. Dawn returns (the engine blends night back to paper) over the dashboard from 01,
a ghost this time; the name draws its outline on "GitHub" and fills; the repository's own
description (its GitHub "About", read 10 Dec 2026) lands on "public"; the address follows on
"repos"; the maker's credit settles after the line (Made by QuirqAI, with the quirq mark).
Then stillness while the music resolves.

[`github-activity/src/scenes/13-close.mjs`](https://github.com/quirq-ai/project-films/blob/main/github-activity/src/scenes/13-close.mjs) · code · 5469 bytes

### _mount.mjs

A crop of a real capture in a mount. CROP is in the capture's 1x pixels (1600 wide; the 2x
file is used for sharpness), M is the mount on screen (x, y, w; the height follows the
crop). X and Y map capture pixels to screen pixels for callouts. The camera, if any, moves
the inner .cam wrapper, never the mount's clip. Notable exports: `mount`, `PL`, `PX`, `PY`.

[`github-activity/src/scenes/_mount.mjs`](https://github.com/quirq-ai/project-films/blob/main/github-activity/src/scenes/_mount.mjs) · code · 1419 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
