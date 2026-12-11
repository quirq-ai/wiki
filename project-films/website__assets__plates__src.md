<!-- quirq-wiki-generated repo=project-films dir=website/assets/plates/src -->

# project-films / website/assets/plates/src

Source: [website/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/website/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### catalog.mjs

catalog: FROM A LIST TO ICONS. How quirq.dev turns the organization's repositories into
desktop icons (FACTS.md, "How it works" 1 to 3): 1 the list: GitHub's REST API, read in the
visitor's browser every five minutes (src/lib/quirqLiveApps.ts:13-14), 58 public repos on 10
Dec 2026; the committed snapshot the built pages start from (34 repos, 13 Oct 2026).

[`website/assets/plates/src/catalog.mjs`](https://github.com/quirq-ai/project-films/blob/main/website/assets/plates/src/catalog.mjs) · code · 7829 bytes

### deploy.mjs

deploy: FROM A PUSH TO THE LIVE SITE. What happens when a commit lands on main (FACTS.md,
"How it works" 7): 1 a push to main: d2f2306 (14 Oct 2026) is the newest, 48a073c (5 Oct)
the first deployed. 2 GitHub Actions, qq website-postsubmit (.github/workflows/qq-website-
postsubmit.yml:1-8): drift check, pnpm install --frozen-lockfile, pnpm build (prebuild:
apps:check and projects:check, package.json:33), pnpm test, result sink.

[`website/assets/plates/src/deploy.mjs`](https://github.com/quirq-ai/project-films/blob/main/website/assets/plates/src/deploy.mjs) · code · 8009 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`website/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/website/assets/plates/src/example.mjs) · code · 2455 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`website/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/website/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`website/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/website/assets/plates/src/lib.mjs) · code · 9082 bytes

### windows.mjs

windows: ONE ADDRESS, ONE WINDOW. What a click on a desktop icon does (FACTS.md, "How it
works" 4 and 5): 1 the icon is a link with state { newWindow: true }
(src/components/OSIcons/AppIcon.tsx:57) to /launch/<repo> (src/lib/quirqApps.ts:47-50); 3 of
the 17 icons frame their site, 14 open their repository window instead
(src/components/Desktop/index.tsx:19-39).

[`website/assets/plates/src/windows.mjs`](https://github.com/quirq-ai/project-films/blob/main/website/assets/plates/src/windows.mjs) · code · 7300 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
