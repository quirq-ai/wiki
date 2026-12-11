<!-- quirq-wiki-generated repo=project-films dir=euler/src/scenes -->

# project-films / euler/src/scenes

Source: [euler/src/scenes](https://github.com/quirq-ai/project-films/tree/main/euler/src/scenes) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### 01-three-apps.mjs

01 · Three apps. The hook: the repo's own screenshot of Euler Home (docs/images/euler-
home.png, last changed 3 Oct 2026, FACTS.md): three cards running on one page.

[`euler/src/scenes/01-three-apps.mjs`](https://github.com/quirq-ai/project-films/blob/main/euler/src/scenes/01-three-apps.mjs) · code · 4129 bytes

### 02-this-is-euler.mjs

02 · This is Euler. The screenshot from 01 sinks to a ghost; Euler's own avatar
(docs/images/euler-avatar.svg) settles and the name draws its outline on "Euler" and fills;
the repo's own description sits under it (package.json:5). On "server" a chip names the one
server and its address (src/server.mjs:76, src/cli.mjs:7); on "home" a second chip, whose
three app icons arrive on "all three apps".

[`euler/src/scenes/02-this-is-euler.mjs`](https://github.com/quirq-ai/project-films/blob/main/euler/src/scenes/02-this-is-euler.mjs) · code · 4736 bytes

### 04-pinned.mjs

04 · Pinned, not copied. The pins plate: each app's own repository, its pin in
infra/repo.toml, setup (app/<id> plus Euler's adapter) and the build the manifest names
(FACTS.md, How it knows each app).

[`euler/src/scenes/04-pinned.mjs`](https://github.com/quirq-ai/project-films/blob/main/euler/src/scenes/04-pinned.mjs) · code · 2113 bytes

### 05-one-server.mjs

05 · One server. The server plate: a browser asks localhost:2713; one Node process listens
on 127.0.0.1:2713 and hands each path to its handler inside the same process (FACTS.md,
Where each app runs). On "2713" the socket is ringed and the HUD badge glows; on "serves"
the routes fan out; on "each" the paths are underlined; on "proxy" and "iframe" the two
designs Euler does not use draw in and are crossed out (docs/architecture.md:17).

[`euler/src/scenes/05-one-server.mjs`](https://github.com/quirq-ai/project-films/blob/main/euler/src/scenes/05-one-server.mjs) · code · 2525 bytes

### 06-start-stop.mjs

06 · Start and stop. The switch plate: Innernet's build, its prepared runtime and its route,
joined by the route's handler (src/compiled.mjs:133-159). On "mounts" the build feeds the
runtime and the switch closes; on "exists" the build is checked and the START line lands.

[`euler/src/scenes/06-start-stop.mjs`](https://github.com/quirq-ai/project-films/blob/main/euler/src/scenes/06-start-stop.mjs) · code · 3813 bytes

### 07-fresh-copy.mjs

07 · A fresh copy. The local run (FACTS.md, The screens): the code at 30e24dc copied to a
scratch folder, nothing set up or built, HOME pointed at an empty folder, Euler started on
port 41713 and Home captured.

[`euler/src/scenes/07-fresh-copy.mjs`](https://github.com/quirq-ai/project-films/blob/main/euler/src/scenes/07-fresh-copy.mjs) · code · 4895 bytes

### 08-open-and-dock.mjs

08 · Open and the dock. The repo's screenshot again, its lower half: the cards' Open buttons
and the dock. On "Open" Innernet's Open button is ringed and its markup is shown above it
(an ordinary <a> to the app's path, app/home/public/euler-home.js:211,247-250); the path
turns to the accent on "path".

[`euler/src/scenes/08-open-and-dock.mjs`](https://github.com/quirq-ai/project-films/blob/main/euler/src/scenes/08-open-and-dock.mjs) · code · 4921 bytes

### 09-close.mjs

09 · Close. The repo's screenshot returns as a ghost; Euler's avatar settles and the name
draws on "Euler"; the README's own line (README.md:6) lands phrase by phrase on "apps",
"home" and "dock"; the repository's address follows; the maker's credit settles under it
(Made by QuirqAI, with the quirq mark). Then stillness while the music resolves. Provides a
default export as the module's public entry.

[`euler/src/scenes/09-close.mjs`](https://github.com/quirq-ai/project-films/blob/main/euler/src/scenes/09-close.mjs) · code · 5442 bytes

### _mount.mjs

A crop of a real capture in a mount. CROP is in the capture's 1x pixels (both Euler screens
are 1440 wide at 1x; the local run also has a 2x file for sharpness), M is the mount on
screen (x, y, w; the height follows the crop). X and Y map capture pixels to screen pixels
for callouts outside the mount; x and y map them to the mount's own pixels, for an overlay
passed in `extra`, which sits inside the camera wrapper and so moves with it.

[`euler/src/scenes/_mount.mjs`](https://github.com/quirq-ai/project-films/blob/main/euler/src/scenes/_mount.mjs) · code · 2261 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
