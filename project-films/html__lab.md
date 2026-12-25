<!-- quirq-wiki-generated repo=project-films dir=html/lab -->

# project-films / html/lab

Source: [html/lab](https://github.com/quirq-ai/project-films/tree/main/html/lab) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### boxes.json

JSON document `boxes.json` whose top-level keys are `chrome`, `firefox`, `webkit`.
Structured data consumed by the surrounding app or tooling.

[`html/lab/boxes.json`](https://github.com/quirq-ai/project-films/blob/main/html/lab/boxes.json) · code · 4419 bytes

### boxes.mjs

The boxes frame 11 draws: the first copies of the big run (lab 4) again, and what each
browser built from each one, as nested lists. The scene draws every browser's own list. node
lab/boxes.mjs writes lab/boxes.json.

[`html/lab/boxes.mjs`](https://github.com/quirq-ai/project-films/blob/main/html/lab/boxes.mjs) · code · 2186 bytes

### browsers.mjs

The three browsers already on this Mac, each with a scratch home and no way out to the
network. chrome: the installed Chrome, through puppeteer-core. firefox: the installed
Firefox, through its own Marionette port. webkit: the system WebKit (Safari's engine) in a
web view with no window. Every one is started here and stopped here. Notable exports:
`chrome`, `firefox`, `webkit`.

[`html/lab/browsers.mjs`](https://github.com/quirq-ai/project-films/blob/main/html/lab/browsers.mjs) · code · 8394 bytes

### damage.mjs

Breaks a page at random, the same way every run: copy n always gets the same damage. Notable
exports: `rng`, `damage`.

[`html/lab/damage.mjs`](https://github.com/quirq-ai/project-films/blob/main/html/lab/damage.mjs) · code · 971 bytes

### h1-settings.txt

Txt file `h1-settings.txt`. accent-color: auto align-content: normal align-items: normal
align-self: auto alignment-baseline: auto anchor-name: none anchor-scope: none animation-
composition: replace animation-delay: 0s animation-direction: normal animation-duration: 0s
animation-fill-mode: none animation-iteration-count: 1 animation-name: none animation-play-
state: running animation-range-end: normal animation-range-start: normal animation-time.

[`html/lab/h1-settings.txt`](https://github.com/quirq-ai/project-films/blob/main/html/lab/h1-settings.txt) · code · 11608 bytes

### kettle.html

HTML document `kettle.html` titled “Trail Kettle”. Trail Kettle Trail Kettle 1.2 L Boils in
four minutes. Price: €64.

[`html/lab/kettle.html`](https://github.com/quirq-ai/project-films/blob/main/html/lab/kettle.html) · code · 312 bytes

### out.txt

Txt file `out.txt`. $ node lab/run.mjs 2026-12-16, macOS 15.4.1, Chrome 159.0.8154.59 ·
Firefox 92.0 · WebKit 20621, Safari 18.4 local server, scratch homes, no outside network.

[`html/lab/out.txt`](https://github.com/quirq-ai/project-films/blob/main/html/lab/out.txt) · code · 7390 bytes

### run.mjs

The lab behind the film: one broken page, opened by the three browsers already on this Mac.
node lab/run.mjs writes lab/out.txt and lab/shots/*.png (about 3 minutes) Everything is
local: a server on a free port of its own, scratch homes under .hyperframes/ (removed at the
end), no outside network. The page and the shop in it are made up.

[`html/lab/run.mjs`](https://github.com/quirq-ai/project-films/blob/main/html/lab/run.mjs) · code · 15145 bytes

### server.mjs

A server on a free port of its own, for one run. Pages are sent as exact bytes, with exactly
the type given. Notable exports: `serve`.

[`html/lab/server.mjs`](https://github.com/quirq-ai/project-films/blob/main/html/lab/server.mjs) · code · 998 bytes

### soup.mjs

A page of random tags, for the limits of the claim: 20 to 40 pieces, the same every run.
Notable exports: `soup`.

[`html/lab/soup.mjs`](https://github.com/quirq-ai/project-films/blob/main/html/lab/soup.mjs) · code · 1239 bytes

### stills.mjs

The stills the film shows: the lab's own pages again, in a smaller view at a higher
resolution. node lab/stills.mjs writes assets/captures/*.png and lab/h1-settings.txt Same
rules as run.mjs: a server on a free port of its own, scratch homes, no outside network.

[`html/lab/stills.mjs`](https://github.com/quirq-ai/project-films/blob/main/html/lab/stills.mjs) · code · 4155 bytes

### trees.mjs

Runs inside a browser: opens every copy in a frame, as a real page load, and writes down the
page the browser built from it: every box in order, with its attributes and its text.
Attributes are sorted by name, as the standard's own parser tests do: their order has no
meaning. Notable exports: `trees`.

[`html/lab/trees.mjs`](https://github.com/quirq-ai/project-films/blob/main/html/lab/trees.mjs) · code · 1989 bytes

### webkit.js

Opens one page in the system WebKit, with no window and no stored data, and runs one script
in it.

[`html/lab/webkit.js`](https://github.com/quirq-ai/project-films/blob/main/html/lab/webkit.js) · code · 904 bytes

_Generated 2026-12-25 12:45 UTC from `main`._
