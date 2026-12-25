<!-- quirq-wiki-generated repo=project-films dir=terraform/assets/plates/src -->

# project-films / terraform/assets/plates/src

Source: [terraform/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/terraform/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### crates-geo.mjs

Frame 19 (screen coordinates, for the plate mounted at MOUNT): the cloud with room for 36.
Notable exports: `DECK`, `COLS`, `FIRST`, `KEY`.

[`terraform/assets/plates/src/crates-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/terraform/assets/plates/src/crates-geo.mjs) · code · 347 bytes

### crates.mjs

crates: THIRTY-SIX TO ADD. A plot on the cloud with nothing on it, and thirty-six crates
that a plan says it would put there, every one of them dashed. And the key for the test: a
paper tag on a string. node assets/plates/src/crates.mjs.

[`terraform/assets/plates/src/crates.mjs`](https://github.com/quirq-ai/project-films/blob/main/terraform/assets/plates/src/crates.mjs) · code · 1557 bytes

### hatch-geo.mjs

The big hatch of frame 08 (screen coordinates, for the plate mounted at MOUNT). Notable
exports: `OPEN`, `BELL`, `SIGN`, `G1`.

[`terraform/assets/plates/src/hatch-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/terraform/assets/plates/src/hatch-geo.mjs) · code · 287 bytes

### hatch.mjs

hatch: ANOTHER PROGRAM. A workshop behind a roller shutter, with a bell on its counter.
Inside is what Terraform does not have: the knowledge of what a database is. node
assets/plates/src/hatch.mjs.

[`terraform/assets/plates/src/hatch.mjs`](https://github.com/quirq-ai/project-films/blob/main/terraform/assets/plates/src/hatch.mjs) · code · 955 bytes

### ledger-geo.mjs

The big page of frame 17 (screen coordinates, for the plate mounted at MOUNT). Notable
exports: `PAGE`, `HEAD`, `ENTRY`, `CW`, `stripY`.

[`terraform/assets/plates/src/ledger-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/terraform/assets/plates/src/ledger-geo.mjs) · code · 339 bytes

### ledger.mjs

ledger: THE STATE FILE, READ CLOSELY. One bound page under its light, with room for two
entries, and under each password a rule that counts its sixteen places. node
assets/plates/src/ledger.mjs.

[`terraform/assets/plates/src/ledger.mjs`](https://github.com/quirq-ai/project-films/blob/main/terraform/assets/plates/src/ledger.mjs) · code · 1231 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`terraform/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/terraform/assets/plates/src/lib.mjs) · code · 9082 bytes

### map-geo.mjs

The map (screen coordinates, for the plate mounted at MOUNT). The password and the photos
are on the left, the database on the right, where they stood in frame 05; the arrow points
to the password. Notable exports: `SHEET`, `PW`, `PAIL`, `DRUM`, `ARROW`, `SLOT`.

[`terraform/assets/plates/src/map-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/terraform/assets/plates/src/map-geo.mjs) · code · 591 bytes

### map.mjs

map: THE FILE AS A MAP. A surveyor's sheet: contours read off a height field (marching
squares), a graticule, a compass, and three stations. The database's arrow points to the
password, because it needs it; nothing points away from the other two. Each thing is there
twice, planned and built, and the frames choose. node assets/plates/src/map.mjs.

[`terraform/assets/plates/src/map.mjs`](https://github.com/quirq-ai/project-films/blob/main/terraform/assets/plates/src/map.mjs) · code · 7185 bytes

### plate.mjs

Writes a plate of this film. Its shapes are given in screen coordinates (1920x1080): the
plate is the 1600x1000 window that starts at (160, 60), so a plate mounted at MOUNT shows
every mark exactly where it was drawn. Layers draw on together (k.drawPlate); groups are
keyed parts that a scene draws on a word of its own. Notable exports: `plate`, `MOUNT`.

[`terraform/assets/plates/src/plate.mjs`](https://github.com/quirq-ai/project-films/blob/main/terraform/assets/plates/src/plate.mjs) · code · 1193 bytes

### plot-geo.mjs

Where things stand on the plot plate (screen coordinates, for the plate mounted at MOUNT).
Notable exports: `DECK`, `DRUM`, `PAIL`, `SIGN`.

[`terraform/assets/plates/src/plot-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/terraform/assets/plates/src/plot-geo.mjs) · code · 273 bytes

### plot.mjs

plot: THE THREE THINGS, ON THE CLOUD. Each is drawn twice: dashed, as the file asks for it,
and solid, as it stands once it is built. Frame 02 shows the first, frame 15 the second. The
password hangs between two posts (the strip itself is src/scenes/_art.mjs). node
assets/plates/src/plot.mjs.

[`terraform/assets/plates/src/plot.mjs`](https://github.com/quirq-ai/project-films/blob/main/terraform/assets/plates/src/plot.mjs) · code · 1330 bytes

### safe-geo.mjs

The safe of frame 18 (screen coordinates, for the plate mounted at MOUNT). Notable exports:
`BODY`, `OPENING`, `LEAF`.

[`terraform/assets/plates/src/safe-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/terraform/assets/plates/src/safe-geo.mjs) · code · 237 bytes

### safe.mjs

safe: GUARD THE FILE. A strongbox with the state file standing in it. The door hangs on the
left and is drawn shut; the scene holds it open and swings it to. node
assets/plates/src/safe.mjs.

[`terraform/assets/plates/src/safe.mjs`](https://github.com/quirq-ai/project-films/blob/main/terraform/assets/plates/src/safe.mjs) · code · 3312 bytes

### shapes.mjs

The things of this film, each drawn once and used everywhere: on the plates, and in the
scenes through src/scenes/_art.mjs. A shape is a list of SVG strings, back to front, with
its own line weights, so that it can be reused at any size without its lines getting thin.
Classes: m main line, d detail, c construction, a accent; pf paper fill (hides what is
behind), if ink fill, lf accent fill, tf accent tint.

[`terraform/assets/plates/src/shapes.mjs`](https://github.com/quirq-ai/project-films/blob/main/terraform/assets/plates/src/shapes.mjs) · code · 24139 bytes

### site.mjs

site: THE PLOT, WITH NOTHING ON IT. The cloud as land, three plots staked out, and the
surveyor's instrument that is Terraform in this film: it measures, it never builds. The
three dashed crates are what it says it would add. node assets/plates/src/site.mjs Notable
exports: `PLOTS`.

[`terraform/assets/plates/src/site.mjs`](https://github.com/quirq-ai/project-films/blob/main/terraform/assets/plates/src/site.mjs) · code · 1298 bytes

_Generated 2026-12-25 12:45 UTC from `main`._
