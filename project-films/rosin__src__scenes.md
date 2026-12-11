<!-- quirq-wiki-generated repo=project-films dir=rosin/src/scenes -->

# project-films / rosin/src/scenes

Source: [rosin/src/scenes](https://github.com/quirq-ai/project-films/tree/main/rosin/src/scenes) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### 01-where-does-a-b-go.mjs

01 · Where does a B go (paper, the hook). The live app (hook.mp4, recorded 10 Dec 2026, no
sign-in): Rosin's opening view of the scanned violin, cropped to the violin (the dock under
it is left out). B4 is touched on the A string at 0.38 s and held: the string lights, the
finger badge "1" sits at the first-finger stop, the bow moves at the bridge. The sound is
the app's own (tools/sound.mjs, group "hook").

[`rosin/src/scenes/01-where-does-a-b-go.mjs`](https://github.com/quirq-ai/project-films/blob/main/rosin/src/scenes/01-where-does-a-b-go.mjs) · code · 3280 bytes

### 02-this-is-rosin.mjs

02 · This is Rosin (paper). The violin from 01 settles under the name: "Rosin" draws its
outline on "Rosin" and fills (its box reaches into the dek's line only by the font's
descent: "Rosin" has no descender, so that overlap is allowed); the promise (the app's
byline "learn the violin", index.html:37, with the portfolio's "one note at a time") sits
under it on "learn".

[`rosin/src/scenes/02-this-is-rosin.mjs`](https://github.com/quirq-ai/project-films/blob/main/rosin/src/scenes/02-this-is-rosin.mjs) · code · 3560 bytes

### 04-the-scan-packed.mjs

04 · The scan, packed (paper, plate "scan"). How the violin travels and is drawn, from the
scan file's own header and PlayCanvas's decode shader in the served bundle: the file and its
2,098,624 splats on "two million"; one splat's four 32-bit words on "packed"; the box that
256 neighbours share on "256"; the graphics card's decode on "graphics"; sorted and blended
on "draws". The frames and panel titles engrave first.

[`rosin/src/scenes/04-the-scan-packed.mjs`](https://github.com/quirq-ai/project-films/blob/main/rosin/src/scenes/04-the-scan-packed.mjs) · code · 2088 bytes

### 05-touch-a-note.mjs

05 · Touch a note (paper). The live app (chart.mp4, 10 Dec 2026): B on the A string is
touched in the fingering chart and held. Three crops of the one recording: the violin's neck
(the A string lights, the finger badge lands at the first-finger stop, the bow moves), the
now panel (B4, "A string · 1st finger", "1st position · 11% of the way to the bridge") and
the chart's four rows (the chart's header row is left out).

[`rosin/src/scenes/05-touch-a-note.mjs`](https://github.com/quirq-ai/project-films/blob/main/rosin/src/scenes/05-touch-a-note.mjs) · code · 5145 bytes

### 06-a-note-becomes-a-place.mjs

06 · A note becomes a place (paper, plate "place"). The A string to scale, nut to bridge,
from Rosin's own code: the B from the chart, 11% of the way, is marked as the plate opens; a
stop for every half step at 1 - 2^(-steps/12) on "half step", the 6% on "six percent"; the
seven first-position fingers on "seven"; third position's three on "three"; fifth to seventh
just after. The string, the rule and the table of string costs engrave first.

[`rosin/src/scenes/06-a-note-becomes-a-place.mjs`](https://github.com/quirq-ai/project-films/blob/main/rosin/src/scenes/06-a-note-becomes-a-place.mjs) · code · 2137 bytes

### 07-notes-or-fingers.mjs

07 · Notes or fingers (paper). The live app (labels.mp4, 10 Dec 2026), zoomed in on the neck
with the B4 held (pressed before the part shown, so it is not counted again): Notes is on,
every stop labelled with its note; on "fingers" the toggle is clicked (an inset shows the
app's own Notes and Fingers buttons) and every stop shows its finger instead.

[`rosin/src/scenes/07-notes-or-fingers.mjs`](https://github.com/quirq-ai/project-films/blob/main/rosin/src/scenes/07-notes-or-fingers.mjs) · code · 4135 bytes

### 09-bow-or-pluck.mjs

09 · Bow or pluck (night). The live app (bowpluck.mp4, 10 Dec 2026), cropped to the violin
and the app's toolbar (the chart below is left out). One recording, shown as two clips with
a jump cut at 3.0 s: D5 bowed and held 2.5 s (the bow moves while it holds), then, from
3.726 s of the recording, Pluck already switched on and two plucked notes, D5 and B4, each
held 1.8 s, ringing and dying away by themselves.

[`rosin/src/scenes/09-bow-or-pluck.mjs`](https://github.com/quirq-ai/project-films/blob/main/rosin/src/scenes/09-bow-or-pluck.mjs) · code · 4483 bytes

### 10-how-a-note-is-made.mjs

10 · How a note is made (night, plate "tone"). Rosin's synth from its own code: no
recordings. The two sawtooth oscillators on "two sawtooth"; the tone filter, level, body,
room and compressor on "through filters"; the body's curve (computed from its seven filters)
on "body"; the bow's vibrato and noise, and the bowed level, on "Bowing"; the plucked level
beside it on "vibrato".

[`rosin/src/scenes/10-how-a-note-is-made.mjs`](https://github.com/quirq-ai/project-films/blob/main/rosin/src/scenes/10-how-a-note-is-made.mjs) · code · 2069 bytes

### 11-auto.mjs

11 · Auto (night). The live app (auto.mp4, 10 Dec 2026), cropped to the violin and the
toolbar (the chart below is left out): Spring, I. Allegro chosen, Orchestra on, Auto
pressed. The button turns to Stop on "Auto"; the solo part plays with the orchestra and
every note lights its string and finger on the scan. The sound is the app's own (group
"auto", which runs on under the next frame).

[`rosin/src/scenes/11-auto.mjs`](https://github.com/quirq-ai/project-films/blob/main/rosin/src/scenes/11-auto.mjs) · code · 4317 bytes

### 12-score-to-strings.mjs

12 · Score to strings (night, plate "auto"). What Auto does, from the served code, while
Spring keeps playing from frame 11 (the same recording's notes, group "auto", fading out at
the end of this frame; the HUD keeps counting them). The first notes of Spring, I.

[`rosin/src/scenes/12-score-to-strings.mjs`](https://github.com/quirq-ai/project-films/blob/main/rosin/src/scenes/12-score-to-strings.mjs) · code · 2545 bytes

### 13-your-own-midi.mjs

13 · Your own MIDI (night, plate "midi").

[`rosin/src/scenes/13-your-own-midi.mjs`](https://github.com/quirq-ai/project-films/blob/main/rosin/src/scenes/13-your-own-midi.mjs) · code · 3686 bytes

### 14-close.mjs

14 · Close (paper). The opening's violin returns, still: B held on the A string, its first
finger badge (hook-b4@2x.png, hook.mp4 at 3.0 s, 10 Dec 2026), and the opening's ring lands
on it again on "B".

[`rosin/src/scenes/14-close.mjs`](https://github.com/quirq-ai/project-films/blob/main/rosin/src/scenes/14-close.mjs) · code · 4337 bytes

### _clips.mjs

Where each recorded clip sits in its frame, shared by the scenes (build time) and by
tools/sound.mjs, which renders the app's own notes to match. All recordings are of the live
site at 1600x900 CSS pixels, recorded at 2x (3200x1800 files); crops and callout points are
in CSS pixels (CAP). `delay` is when the video starts after its frame starts; `ms` is the
clip time it starts at (data-media-start).

[`rosin/src/scenes/_clips.mjs`](https://github.com/quirq-ai/project-films/blob/main/rosin/src/scenes/_clips.mjs) · code · 5514 bytes

### _kit.mjs

Shared by the rosin scenes (build time only; motion() stays self-contained). Copied from
grovesong/src/scenes/_kit.mjs (itself from galaxy) with Rosin's capture size. still(): a
crop of a real capture in a mount. CROP is in CSS pixels of the 1600x900 page (the files are
2x); M is the mount on screen (x, y, w; the height follows the crop). X and Y map page
pixels to screen pixels for callouts.

[`rosin/src/scenes/_kit.mjs`](https://github.com/quirq-ai/project-films/blob/main/rosin/src/scenes/_kit.mjs) · code · 4518 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
