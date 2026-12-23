<!-- quirq-wiki-generated repo=project-films dir=where-the-json-lives/assets/plates/src -->

# project-films / where-the-json-lives/assets/plates/src

Source: [where-the-json-lives/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/where-the-json-lives/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### close-geo.mjs

The same wall, close: the top left corner of its second cabinet, 33.5 times the size it has
in wall-geo.mjs. Tags 1001 to 1008 in the first row, then 1021, 1041 ...; tag 1042 is the
second drawer of the third row, in both. Notable exports: `D`, `tagAt`, `front`, `HOME`.

[`where-the-json-lives/assets/plates/src/close-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/where-the-json-lives/assets/plates/src/close-geo.mjs) · code · 577 bytes

### desk-geo.mjs

Where everything is at the desk, for 09 to 13 (screen pixels). Notable exports: `G`, `CARD`.

[`where-the-json-lives/assets/plates/src/desk-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/where-the-json-lives/assets/plates/src/desk-geo.mjs) · code · 738 bytes

### desk.mjs

desk: THE DESK, in the same office. A window on the street at the left, four shelves at the
right, the desk along the bottom. Keyed groups: street, rain, out (the owner outside, under
her umbrella, between the houses and the window's bars), bars (the window's frame, in front
of her), cal (the calendar, which 13 takes off the wall to make room for the scales). What
moves (the cards, the hands, the umbrella on shelf 3) is drawn by the scenes.

[`where-the-json-lives/assets/plates/src/desk.mjs`](https://github.com/quirq-ai/project-films/blob/main/where-the-json-lives/assets/plates/src/desk.mjs) · code · 5806 bytes

### drawers.mjs

drawers: THE SAME WALL, CLOSE. One cabinet's corner, drawer by drawer, each with the name of
the file in it. Keyed groups: home (the front of drawer 1042, which comes out), in (the
inside it leaves behind), names (the files' names), hook (what the umbrella hangs on). node
assets/plates/src/drawers.mjs.

[`where-the-json-lives/assets/plates/src/drawers.mjs`](https://github.com/quirq-ai/project-films/blob/main/where-the-json-lives/assets/plates/src/drawers.mjs) · code · 3934 bytes

### ink.mjs

ink: the drawing engine behind this film's plates (from the publish and subscribe film of
the same batch, with Art added at the end). A Sheet keeps every line as points, in screen
coordinates (1920 x 1080), so a plate is mounted at 1:1 over the whole frame and a label in
a scene can be placed by the same numbers.

[`where-the-json-lives/assets/plates/src/ink.mjs`](https://github.com/quirq-ai/project-films/blob/main/where-the-json-lives/assets/plates/src/ink.mjs) · code · 13991 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`where-the-json-lives/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/where-the-json-lives/assets/plates/src/lib.mjs) · code · 9082 bytes

### parts.mjs

parts: the things that come back through the film, drawn once. Each takes a sheet (or an
Art, for a thing that moves), where it stands, a scale, and the layers its lines (m) and its
detail (d) go on. shut, open, mark the umbrella: hanging by its crook, open in the rain, and
as a pin on the wall tag a luggage tag on a string hat .

[`where-the-json-lives/assets/plates/src/parts.mjs`](https://github.com/quirq-ai/project-films/blob/main/where-the-json-lives/assets/plates/src/parts.mjs) · code · 12127 bytes

### street.mjs

street: the row of houses outside, seen through the tram's window and the office's. Drawn
into a keyed group with the window as its clip, so that a scene can move it. Notable
exports: `houses`, `lamp`, `rain`.

[`where-the-json-lives/assets/plates/src/street.mjs`](https://github.com/quirq-ai/project-films/blob/main/where-the-json-lives/assets/plates/src/street.mjs) · code · 2839 bytes

### tram.mjs

tram: THE TRAM, FROM INSIDE. Windows with the street going by, the rail the umbrella hangs
on, straps, seats, and the line's number: the whole width of the picture, with nobody in it.
Scene 01 closes it down to its first window (x 62 to 968). Painted back to front: shell,
street (cut by the windows, so that it can move), rain, four (the number), seat, rail. node
assets/plates/src/tram.mjs.

[`where-the-json-lives/assets/plates/src/tram.mjs`](https://github.com/quirq-ai/project-films/blob/main/where-the-json-lives/assets/plates/src/tram.mjs) · code · 5628 bytes

### wall-geo.mjs

Where everything is in the office, seen whole (screen pixels): 20 cabinets of 1,000 drawers
on two floors, each 20 across and 50 down, so every one of the 20,000 is drawn and has its
own place. Tag n is in cabinet (n - 1) / 1000, then left to right, row by row. Notable
exports: `W`, `cab`, `cell`, `BLUE`, `C`.

[`where-the-json-lives/assets/plates/src/wall-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/where-the-json-lives/assets/plates/src/wall-geo.mjs) · code · 1275 bytes

### wall.mjs

wall: THE OFFICE, WHOLE. Every one of its 20,000 drawers, in 20 cabinets on two floors, with
a gallery, a ladder and one clerk for scale. Keyed groups: open (the same drawers, pulled
out: one rectangle a cabinet, revealed from the top), line (the frame that makes it one
file), counter (the program that stands in front of it), slot (the opening the printed list
comes out of). node assets/plates/src/wall.mjs.

[`where-the-json-lives/assets/plates/src/wall.mjs`](https://github.com/quirq-ai/project-films/blob/main/where-the-json-lives/assets/plates/src/wall.mjs) · code · 4464 bytes

_Generated 2026-12-23 12:48 UTC from `main`._
