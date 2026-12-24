<!-- quirq-wiki-generated repo=project-films dir=minutes/assets/plates/src -->

# project-films / minutes/assets/plates/src

Source: [minutes/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/minutes/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### call.mjs

call: ONE MADE-UP CALL. Maya's laptop on the left (she records), Theo's on the right (the
other side), the call between them with its topic, and the EXAMPLE stamp: both people and
the call are invented (FACTS.md "The made-up call"). The layers hold only the guides; each
part is a keyed group the scene draws on its word: maya, theo, call, ex. node
assets/plates/src/call.mjs.

[`minutes/assets/plates/src/call.mjs`](https://github.com/quirq-ai/project-films/blob/main/minutes/assets/plates/src/call.mjs) · code · 3180 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`minutes/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/minutes/assets/plates/src/example.mjs) · code · 2455 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`minutes/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/minutes/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`minutes/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/minutes/assets/plates/src/lib.mjs) · code · 9082 bytes

### pieces.mjs

pieces: A PIECE EVERY SECOND. The page's MediaRecorder hands over a piece every 1000 ms
(minutes/web/recorder.js:163); the page sends each with PUT .../chunk?offset=
(recorder.js:39-79); the program appends it and flushes it to disk
(minutes/store.py:109-136). The call's first six seconds as six pieces; the sixth carried
offset 55986 in the LOCAL RUN (FACTS.md).

[`minutes/assets/plates/src/pieces.mjs`](https://github.com/quirq-ai/project-films/blob/main/minutes/assets/plates/src/pieces.mjs) · code · 3993 bytes

### sides.mjs

sides: KNOWN, NOT GUESSED. The call's two tracks on one time axis, each phrase where it was
really said (transcript.json, LOCAL RUN): Maya's three on the left channel, Theo's three on
the right. Each track is transcribed on its own and the lines are put back in time order
(minutes/listen.py:1-11, :197-206, :215). Then the limit: two people on the far end would
still be one track, one label (README.md:57).

[`minutes/assets/plates/src/sides.mjs`](https://github.com/quirq-ai/project-films/blob/main/minutes/assets/plates/src/sides.mjs) · code · 3562 bytes

### tracks.mjs

tracks: TWO SIDES, TWO TRACKS. The microphone (Maya) and the shared tab's sound (Theo) go
into the browser's ChannelMergerNode, input 0 and input 1, and come out as one recording
with two channels, kept apart in tracks.webm: left your microphone, right the computer
(minutes/web/recorder.js:136-140, minutes/store.py:3-11). The merger engraves first, an
empty place; the scene draws each side on its word: mic, left, tab, right, file, quote.

[`minutes/assets/plates/src/tracks.mjs`](https://github.com/quirq-ai/project-films/blob/main/minutes/assets/plates/src/tracks.mjs) · code · 4182 bytes

_Generated 2026-12-24 12:53 UTC from `main`._
