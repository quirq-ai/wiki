<!-- quirq-wiki-generated repo=project-films dir=heartwood/src/scenes -->

# project-films / heartwood/src/scenes

Source: [heartwood/src/scenes](https://github.com/quirq-ai/project-films/tree/main/heartwood/src/scenes) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### 01-an-old-tree.mjs

01 · An old tree. The live tree, the camera circling it and rings of light running out on
the beat (orbit.mp4, recorded live on 10 Dec 2026, interface hidden). The HUD counts the
splats up to 5,933,121 (lod-meta.json, the finest level) as the narrator says "5.9 million";
on "heartbeat" the frame gives one small lub, dub. Provides a default export as the module's
public entry.

[`heartwood/src/scenes/01-an-old-tree.mjs`](https://github.com/quirq-ai/project-films/blob/main/heartwood/src/scenes/01-an-old-tree.mjs) · code · 1970 bytes

### 02-heartwood.mjs

02 · Heartwood. The live page from the start (open.mp4): the intro card with its Begin
button, then the tree and its rings. The left column names the three things you can do, each
on the narrator's word: play it music, tap it, write it a song (README:3-5, 41-43). The crop
leaves out the hint toast and the control dock at the foot of the page. Provides a default
export as the module's public entry.

[`heartwood/src/scenes/02-heartwood.mjs`](https://github.com/quirq-ai/project-films/blob/main/heartwood/src/scenes/02-heartwood.mjs) · code · 2951 bytes

### 04-a-gaussian-splat.mjs

04 · A Gaussian splat (plate 1). One splat engraves first: its contour, its inner contours
and the cross-section of its falloff. Then the narrator's words key in its parts: the soft
falloff, the position, the size on three axes, the tilt, the colour and opacity (the shader
hooks of pulse.js: modifySplatCenter, modifySplatRotationScale, modifySplatColor).

[`heartwood/src/scenes/04-a-gaussian-splat.mjs`](https://github.com/quirq-ai/project-films/blob/main/heartwood/src/scenes/04-a-gaussian-splat.mjs) · code · 2304 bytes

### 05-lub-dub.mjs

05 · Lub, dub. The live tree in the Heart mood (64 bpm), camera still, UI hidden: rings of
light run out from the foot of the trunk on every beat. The foot of the trunk is ringed on
"trunk"; the two ring strengths (main.js onMusic: kick 0.95 x 1, dub 0.5 x 0.62) draw as
bars on "lub" and "dub". Provides a default export as the module's public entry.

[`heartwood/src/scenes/05-lub-dub.mjs`](https://github.com/quirq-ai/project-films/blob/main/heartwood/src/scenes/05-lub-dub.mjs) · code · 4214 bytes

### 06-from-beat-to-light.mjs

06 · From beat to light (plate 2).

[`heartwood/src/scenes/06-from-beat-to-light.mjs`](https://github.com/quirq-ai/project-films/blob/main/heartwood/src/scenes/06-from-beat-to-light.mjs) · code · 2166 bytes

### 07-a-tap.mjs

07 · A tap. The live tree, camera still (tap.mp4): three taps, each sending a ripple of
light out from the spot it hits (main.js:568-578, a ring of shape 1 at the picked point).
The first at the foot of the trunk, the second high in the crown, the third out on a limb; a
marker lands on each tap as it happens.

[`heartwood/src/scenes/07-a-tap.mjs`](https://github.com/quirq-ai/project-films/blob/main/heartwood/src/scenes/07-a-tap.mjs) · code · 3713 bytes

### 09-the-studio.mjs

09 · The studio (night). The live studio at dusk (studio-night.mp4, the Heart song playing,
camera still): six parts, each one bar of sixteen steps (studio.js:9-16, song.js:6-11), the
melody's rows the key's scale so every square is in key (README:67-70), and the Link button
that copies a link to the song, #s= and 56 characters (README:82, song.js:270-273). Numbered
marks land on the panel on the narrator's words, each with its line on the right.

[`heartwood/src/scenes/09-the-studio.mjs`](https://github.com/quirq-ai/project-films/blob/main/heartwood/src/scenes/09-the-studio.mjs) · code · 5132 bytes

### 10-six-parts.mjs

10 · Six parts, six lights (plate 3, night). The six parts of a studio song (studio.js:9-16)
and the light each one makes (README:85-88, main.js:510-551): the legend and the tree
engrave first; then the heart's rings, the chords' swell and the melody's sheet through the
trunk key in on the narrator's words, the notes on "trunk" and "higher notes higher up"
last.

[`heartwood/src/scenes/10-six-parts.mjs`](https://github.com/quirq-ai/project-films/blob/main/heartwood/src/scenes/10-six-parts.mjs) · code · 1873 bytes

### 11-close.mjs

11 · Close (dawn). The tree at dusk, live (dusk.mp4: the Dusk control at its height, camera
circling), beside the name, the line, the address, the tree scan's CC BY 4.0 credit
(README:11-14, required by its licence) and the maker's mark (the repo is quirq-
ai/heartwood). Provides a default export as the module's public entry.

[`heartwood/src/scenes/11-close.mjs`](https://github.com/quirq-ai/project-films/blob/main/heartwood/src/scenes/11-close.mjs) · code · 3927 bytes

### _clip.mjs

A real screen recording (assets/captures/*.mp4, 1280x800, recorded live with shoot.mjs)
shown in a mount. HyperFrames owns video playback, and a timed <video> may not sit inside a
timed scene, so the video goes in the scene's extra(ctx) layer: a full-frame wrapper (.vcam)
above the scenes, positioned exactly over the mount frame the scene draws in html(ctx).
Callouts that land on the picture go in a timed overlay (.ocam) above it.

[`heartwood/src/scenes/_clip.mjs`](https://github.com/quirq-ai/project-films/blob/main/heartwood/src/scenes/_clip.mjs) · code · 2839 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
