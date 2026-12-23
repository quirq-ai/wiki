<!-- quirq-wiki-generated repo=project-films dir=page-registries/assets/plates/src -->

# project-films / page-registries/assets/plates/src

Source: [page-registries/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/page-registries/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### box.mjs

Writes a plate of any size (lib.mjs writes 1600 x 1000 only), with its five layers and the
keyed groups a scene reveals on words of its own: <g class="K K-name">. Notable exports:
`writeBox`.

[`page-registries/assets/plates/src/box.mjs`](https://github.com/quirq-ai/project-films/blob/main/page-registries/assets/plates/src/box.mjs) · code · 1198 bytes

### cut.mjs

Small geometry for the plates: cutting lines where something stands in front of them,
hatching inside an outline, rings along a coast. No fills are needed: a hidden line is never
drawn. Notable exports: `cut`, `hatchIn`, `thin`, `rings`, `pack`, `r1`, `d`, `inside`, and
1 more.

[`page-registries/assets/plates/src/cut.mjs`](https://github.com/quirq-ai/project-films/blob/main/page-registries/assets/plates/src/cut.mjs) · code · 6966 bytes

### dots-geo.mjs

The map of dots: a Mercator window on Japan, and a small world for the others. Notable
exports: `DOTS`, `place`, `small`.

[`page-registries/assets/plates/src/dots-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/page-registries/assets/plates/src/dots-geo.mjs) · code · 548 bytes

### dots.mjs

dots: EVERY GATE IN THE WORLD WITH THE LABEL. One dot for each of the 14,028 records in the
map's planet file of 7 December 2026 (lab/data/gates-2026-12-07.json), and nothing else: no
coast is drawn. Japan draws itself. It stands where the plan stands (1060 x 668). Those
outside the big window are in the small one, so that every dot really is there. Two layers
of the same dots: K-a waits in ink, K-b is the same gates drawn, in the accent.

[`page-registries/assets/plates/src/dots.mjs`](https://github.com/quirq-ai/project-films/blob/main/page-registries/assets/plates/src/dots.mjs) · code · 2719 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`page-registries/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/page-registries/assets/plates/src/example.mjs) · code · 2455 bytes

### gates-geo.mjs

Where the two gates stand in the opening landscape (gates.mjs), and the size of each one's
own plate. `cx` and `base` are the foot of a gate inside its plate, `s` its pixels a unit.
Notable exports: `LAND`, `GATE`, `spot`.

[`page-registries/assets/plates/src/gates-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/page-registries/assets/plates/src/gates-geo.mjs) · code · 551 bytes

### gates.mjs

gates-land, gate-famous, gate-road: TWO GATES BY ONE SHORE. The film opens on them and ends
on them. The gates are plates of their own, so that a scene can carry them from the
landscape to their place beside the map. A drawing, not to scale; the two stand 185 m apart.
node assets/plates/src/gates.mjs.

[`page-registries/assets/plates/src/gates.mjs`](https://github.com/quirq-ai/project-films/blob/main/page-registries/assets/plates/src/gates.mjs) · code · 9818 bytes

### key-geo.mjs

The key: a table with two columns, in its own pixels (570 x 668, the same height as the
plan). Notable exports: `KW`, `HEAD`, `ROWS`, `rowY`, `FOOT`, `LABEL`, `DRAW_X`.

[`page-registries/assets/plates/src/key-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/page-registries/assets/plates/src/key-geo.mjs) · code · 768 bytes

### key.mjs

key: THE TABLE WITH TWO COLUMNS. The map's key, beside the plan in every frame from 04 on.
On the left a label, on the right how to draw it. More than 150 rows in the real one, cut to
these; the drawings are the map's own signs. Each row's two cells are keyed groups (K-l-
bench, K-d-bench), so that a scene fills the columns one after the other and frame 08 adds
the last row. node assets/plates/src/key.mjs.

[`page-registries/assets/plates/src/key.mjs`](https://github.com/quirq-ai/project-films/blob/main/page-registries/assets/plates/src/key.mjs) · code · 4717 bytes

### lantern-geo.mjs

The paper lantern's own size, in its own pixels. Notable exports: `W`.

[`page-registries/assets/plates/src/lantern-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/page-registries/assets/plates/src/lantern-geo.mjs) · code · 83 bytes

### lantern.mjs

lantern: A PAPER LANTERN, the thing a made-up shop sells in frame 13 (410 x 548). An
ordinary round one: a paper skin over hoops, a cap above and below, a cord and a tassel. No
real product is drawn. node assets/plates/src/lantern.mjs.

[`page-registries/assets/plates/src/lantern.mjs`](https://github.com/quirq-ai/project-films/blob/main/page-registries/assets/plates/src/lantern.mjs) · code · 3811 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`page-registries/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/page-registries/assets/plates/src/lib.mjs) · code · 9082 bytes

### night-geo.mjs

The famous gate from the water: where it stands in its plate, and where things can hang from
it. Notable exports: `NIGHT`, `on`.

[`page-registries/assets/plates/src/night-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/page-registries/assets/plates/src/night-geo.mjs) · code · 386 bytes

### night.mjs

night: THE FAMOUS GATE, FROM THE WATER. Night, a low moon behind thin cloud, the hills of
the other shore, and the gate with its feet in the sea and its picture under it. It stands
where the plan stands (1060 x 668), so the key beside it does not move. Its labels hang from
the long beam. node assets/plates/src/night.mjs.

[`page-registries/assets/plates/src/night.mjs`](https://github.com/quirq-ai/project-films/blob/main/page-registries/assets/plates/src/night.mjs) · code · 3531 bytes

### shore-data.json

JSON document `shore-data.json` whose top-level keys are `credit`, `note`, `coast`, `roads`,
`buildings`, `streams`, `ponds`, `wood`, `trees`, `benches`, `toilets`, `fence_gates`, and 4
more. Structured data consumed by the surrounding app or tooling.

[`page-registries/assets/plates/src/shore-data.json`](https://github.com/quirq-ai/project-films/blob/main/page-registries/assets/plates/src/shore-data.json) · code · 57525 bytes

### shore-geo.mjs

Where everything on the plan of the shore is, in the plan's own pixels (1060 x 668), from
the map's data (shore-data.json). The plan keeps this place and this scale in every frame.
Notable exports: `PW`, `S`, `px`, `COAST`, `ROADS`, `FAMOUS_ID`, `BUILDINGS`, `STREAMS`, and
12 more.

[`page-registries/assets/plates/src/shore-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/page-registries/assets/plates/src/shore-geo.mjs) · code · 2165 bytes

### shore.mjs

shore: THE SHORE, SEEN FROM ABOVE. The real shore of the two gates, engraved from the map's
own data (shore-data.json): the coast with its water lines, the roads, the hill.

[`page-registries/assets/plates/src/shore.mjs`](https://github.com/quirq-ai/project-films/blob/main/page-registries/assets/plates/src/shore.mjs) · code · 8596 bytes

### signs.mjs

The map's own signs, as its style has them at v6.1.0 (lab/data/v6.1.0/symbols, CC0), placed
by their middle. A tree is a circle there too. `cls` lets a scene bring one in by itself.
Notable exports: `sign`, `FIVE`.

[`page-registries/assets/plates/src/signs.mjs`](https://github.com/quirq-ai/project-films/blob/main/page-registries/assets/plates/src/signs.mjs) · code · 2245 bytes

### torii.mjs

Two shrine gates, drawn as lines, in metres first and in pixels last. What stands behind
something is cut away (cut.mjs), so the drawing needs no fills. great(): the famous gate,
after its own description (miyajima.or.jp: about 16.8 m high, a crossbeam of about 23 m, two
main pillars, four smaller ones that hold them, a thatched roof). plain(): a simple shrine
gate. Nothing is known here about how tall the one on the road is.

[`page-registries/assets/plates/src/torii.mjs`](https://github.com/quirq-ai/project-films/blob/main/page-registries/assets/plates/src/torii.mjs) · code · 11838 bytes

_Generated 2026-12-23 12:48 UTC from `main`._
