<!-- quirq-wiki-generated repo=project-films dir=tube/src/scenes -->

# project-films / tube/src/scenes

Source: [tube/src/scenes](https://github.com/quirq-ai/project-films/tree/main/tube/src/scenes) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### 01-open.mjs

01 · Forty-one films. The live home page (10 Dec 2026, no sign-in, home-tall: a 1600 x 1800
capture): the header with its search, the site's heading and count, the category chips and
the grid of films. The camera holds on the heading while the count lands ("Forty-one", the
catalog's count that day), then glides down the grid. Then the name on "qtube" (the site's
name since the rename that brought it to 41) and the promise in the site's own words.

[`tube/src/scenes/01-open.mjs`](https://github.com/quirq-ai/project-films/blob/main/tube/src/scenes/01-open.mjs) · code · 2834 bytes

### 03-find.mjs

03 · Find. The live home page (10 Dec 2026, find.mp4, a 1600 x 1000 recording, no sign-in):
"planet" is typed into the search a letter at a time and the grid narrows to the four films
whose tagline or summary says it (none has it in its name); then the search is cleared and
the Games and simulations chip picks its eleven. All of it happens in the page, without a
reload (FACTS.md).

[`tube/src/scenes/03-find.mjs`](https://github.com/quirq-ai/project-films/blob/main/tube/src/scenes/03-find.mjs) · code · 5048 bytes

### 04-follow.mjs

04 · Follow. The live watch page for Galaxy (10 Dec 2026, watch-tall, a 1600 x 1700 capture,
no sign-in): the player, the film's name and maker, then "In this film" (every frame and
chapter card with its time) and, beside it, "Up next" with the other forty films and the
Autoplay switch (FACTS.md). The camera glides down to the chapters on "chapters".

[`tube/src/scenes/04-follow.mjs`](https://github.com/quirq-ai/project-films/blob/main/tube/src/scenes/04-follow.mjs) · code · 7167 bytes

### 05-share.mjs

05 · Share. The live Share dialog on Galaxy's watch page (10 Dec 2026, share@2x.png: opened
at 1:02 with ?t=62, then "Start at 1:02" ticked). It gives three things (FACTS.md): the link
(with ?t= when Start at is ticked), the embed code (an iframe of /embed/<id>, with ?start=),
and the video file (/media/<id>.mp4). Each is boxed on its word; the side column repeats the
values the dialog shows, large enough to read.

[`tube/src/scenes/05-share.mjs`](https://github.com/quirq-ai/project-films/blob/main/tube/src/scenes/05-share.mjs) · code · 4905 bytes

### 06-any-page.mjs

06 · Any page. A local test page of our own (127.0.0.1, in the scratchpad, not part of
qtube), recorded on 10 Dec 2026 (embed-test.mp4): a click pastes the embed code exactly as
the live watch page gives it for Galaxy Sandbox, and the live player loads inside it (the
browser had opened the player once before, so it came up from its cache).

[`tube/src/scenes/06-any-page.mjs`](https://github.com/quirq-ai/project-films/blob/main/tube/src/scenes/06-any-page.mjs) · code · 3817 bytes

### 08-player.mjs

08 · The player (night). The player plate (assets/plates/src/player.mjs): the embed address
and its six options, any page framing the player, the messages the page sends and the ones
the player answers with, and the captions it leaves off.

[`tube/src/scenes/08-player.mjs`](https://github.com/quirq-ai/project-films/blob/main/tube/src/scenes/08-player.mjs) · code · 2141 bytes

### 09-addresses.mjs

09 · The addresses (night). The routes plate (assets/plates/src/routes.mjs): five public
addresses each film has, as the site serves them (FACTS.md).

[`tube/src/scenes/09-addresses.mjs`](https://github.com/quirq-ai/project-films/blob/main/tube/src/scenes/09-addresses.mjs) · code · 2062 bytes

### 10-catalog.mjs

10 · The catalog (night). The catalog plate (assets/plates/src/catalog.mjs): how the site's
list of films is built from the series' own files (FACTS.md). The catalog and what it feeds
draw with the plate; the series' folder lands on "series", each project's entry on "entry",
the film's brief (its message, the description) on "brief", and the chapters read from the
film's frames and cards on "chapters", where the HUD counts the catalog's chapters.

[`tube/src/scenes/10-catalog.mjs`](https://github.com/quirq-ai/project-films/blob/main/tube/src/scenes/10-catalog.mjs) · code · 2118 bytes

### 11-layers.mjs

11 · One layer per film (night). The layers plate (assets/plates/src/layers.mjs): the image
the site ships in, from the bottom: Node 22 on Alpine without npm, npx or yarn, one layer
per film in name order, the small parts that change on top (FACTS.md).

[`tube/src/scenes/11-layers.mjs`](https://github.com/quirq-ai/project-films/blob/main/tube/src/scenes/11-layers.mjs) · code · 2114 bytes

### 12-close.mjs

12 · Close. Dawn returns over a ghost of the home page from the open (home-tall, a live
capture of 10 Dec 2026). The open's count returns on "Forty-one"; "a page", "a player" and
"a link" land on their words, then leave as the name draws itself on "qtube": the site's own
mark, the q tile followed by "tube" (its header and footer since the rename), outlined, then
filled.

[`tube/src/scenes/12-close.mjs`](https://github.com/quirq-ai/project-films/blob/main/tube/src/scenes/12-close.mjs) · code · 8086 bytes

### _kit.mjs

Shared by the qtube scenes (build time only; motion() stays self-contained). still(): a crop
of a real capture in a mount. CROP is in the capture's 1x pixels (1600x1000, or `size` for a
taller page; the 2x file is used for sharpness), M is the mount on screen (x, y, w; the
height follows the crop). X and Y map page pixels to screen pixels for callouts.

[`tube/src/scenes/_kit.mjs`](https://github.com/quirq-ai/project-films/blob/main/tube/src/scenes/_kit.mjs) · code · 7112 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
