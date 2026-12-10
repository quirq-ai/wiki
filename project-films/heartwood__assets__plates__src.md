<!-- quirq-wiki-generated repo=project-films dir=heartwood/assets/plates/src -->

# project-films / heartwood/assets/plates/src

Source: [heartwood/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/heartwood/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### beat.mjs

beat: FROM BEAT TO LIGHT. Left, the audio clock: notes scheduled 0.14 s ahead of now
(music.js:196), a beat heard (audio.js heardTime). Middle, the tree in elevation on its
ground: a ring sets off from the foot of the trunk (main.js onMusic, kick). Right, the
shader (pulse.js): once per splat, every frame, it lifts, swells and lights the splats a
ring passes (modifySplatCenter, modifySplatRotationScale, modifySplatColor).

[`heartwood/assets/plates/src/beat.mjs`](https://github.com/quirq-ai/project-films/blob/main/heartwood/assets/plates/src/beat.mjs) · code · 5585 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`heartwood/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/heartwood/assets/plates/src/example.mjs) · code · 2455 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`heartwood/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/heartwood/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`heartwood/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/heartwood/assets/plates/src/lib.mjs) · code · 9082 bytes

### parts.mjs

parts: SIX PARTS, SIX LIGHTS. Left, the six parts of a song in the studio (studio.js:9-16)
with the light each one makes (README:85-88, main.js onMusic). Right, the tree in elevation
with those lights: heart rings along the ground, the bass's slower, wider ring, each chord's
slow swell, sparkles in the crown, and the melody on an upright sheet through the trunk:
left to right through the bar, higher notes higher up (main.js scorePoint).

[`heartwood/assets/plates/src/parts.mjs`](https://github.com/quirq-ai/project-films/blob/main/heartwood/assets/plates/src/parts.mjs) · code · 5447 bytes

### splat.mjs

splat: A GAUSSIAN SPLAT. Left, one splat: a soft ellipse with its centre (position), its
axes (size, scale on three axes), its tilt (rotation) and its colour and opacity, over a
cross-section of its Gaussian falloff. Right, the tree drawn as many small splats. The film
shows this plate at 1:1 with its top 30 units above the frame, so the drawing lives in y 230
to 905.

[`heartwood/assets/plates/src/splat.mjs`](https://github.com/quirq-ai/project-films/blob/main/heartwood/assets/plates/src/splat.mjs) · code · 6630 bytes

_Generated 2026-12-10 21:30 UTC from `main`._
