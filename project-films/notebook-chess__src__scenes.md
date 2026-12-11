<!-- quirq-wiki-generated repo=project-films dir=notebook-chess/src/scenes -->

# project-films / notebook-chess/src/scenes

Source: [notebook-chess/src/scenes](https://github.com/quirq-ai/project-films/tree/main/notebook-chess/src/scenes) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### 01-your-move.mjs

01 · Your move.

[`notebook-chess/src/scenes/01-your-move.mjs`](https://github.com/quirq-ai/project-films/blob/main/notebook-chess/src/scenes/01-your-move.mjs) · code · 2391 bytes

### 02-this-is-notebook-chess.mjs

02 · This is Notebook Chess. The open's board sinks to a ghost; the name draws its outline
on "Notebook" and fills; the page's own subtitle sits under it (index.html:17); the app's
three JavaScript files arrive as tabs on their words, with their real line counts (FACTS.md:
engine.js 620, doodle.js 281, app.js 467), and the note that they are served as written.
Provides a default export as the module's public entry.

[`notebook-chess/src/scenes/02-this-is-notebook-chess.mjs`](https://github.com/quirq-ai/project-films/blob/main/notebook-chess/src/scenes/02-this-is-notebook-chess.mjs) · code · 4374 bytes

### 04-four-opponents.mjs

04 · Four opponents. The live page's settings block after each opponent answered 1.e4 (10
Dec 2026, FACTS.md, opp-0..3): the select reads doodler, classmate, club player, shows off
(index.html:46-49), and under the buttons the page's own readout of that reply's search,
depth 1 to 4 and 30, 651, 4,216, 40,579 positions. All four arrive at once; each is ringed
on its name, its readout underlined, and the HUD's POSITIONS takes the number.

[`notebook-chess/src/scenes/04-four-opponents.mjs`](https://github.com/quirq-ai/project-films/blob/main/notebook-chess/src/scenes/04-four-opponents.mjs) · code · 2576 bytes

### 05-touch-a-piece.mjs

05 · Touch a piece. The live board against the doodler after 5...d5 (10 Dec 2026, FACTS.md,
f2-p10 then f2-select-10): on "piece" the c3 knight is touched and the page draws its ring,
a dot on each square it can go to (a4, b5, e2, b1) and a red circle on what it can take (the
d5 pawn) (app.js:148-172).

[`notebook-chess/src/scenes/05-touch-a-piece.mjs`](https://github.com/quirq-ai/project-films/blob/main/notebook-chess/src/scenes/05-touch-a-piece.mjs) · code · 3633 bytes

### 06-take-back-flip-black.mjs

06 · Take back, flip, black.

[`notebook-chess/src/scenes/06-take-back-flip-black.mjs`](https://github.com/quirq-ai/project-films/blob/main/notebook-chess/src/scenes/06-take-back-flip-black.mjs) · code · 4861 bytes

### 08-depth-and-noise.mjs

08 · Depth and noise. The search plate: four columns, one per opponent. Each tree draws on
as the narrator counts "one to four", the HUD's POSITIONS taking the live readouts of 04;
the readouts settle under them on "deep"; the noise bands on "noise"; and on "blunder" the
accent spans the doodler's 180 points (engine.js:600-616, FACTS.md). Provides a default
export as the module's public entry.

[`notebook-chess/src/scenes/08-depth-and-noise.mjs`](https://github.com/quirq-ai/project-films/blob/main/notebook-chess/src/scenes/08-depth-and-noise.mjs) · code · 1967 bytes

### 09-the-score.mjs

09 · The score. The values as bars over the app's own pieces, the knight's table beside them
(engine.js:451-471, 521-541). The pawn's 100 and the queen's 900 are underlined on their
words; the table's numbers write in on "table"; on "good squares" the accent rings the four
centre squares (+20) and a corner (-50). Provides a default export as the module's public
entry.

[`notebook-chess/src/scenes/09-the-score.mjs`](https://github.com/quirq-ai/project-films/blob/main/notebook-chess/src/scenes/09-the-score.mjs) · code · 1466 bytes

### 10-the-rules.mjs

10 · The rules. The legal-move loop (engine.js:279-287): generate, then make on "tried", the
king question on "king", KEEP in the accent on "safe", unmake and the loop after it; on
"None" the two ends, checkmate and stalemate (engine.js:396-400); and the perft check
(perft.mjs, run 10 Dec 2026: 22 of 22 counts), the HUD's POSITIONS taking its 4,865,609.
Provides a default export as the module's public entry.

[`notebook-chess/src/scenes/10-the-rules.mjs`](https://github.com/quirq-ai/project-films/blob/main/notebook-chess/src/scenes/10-the-rules.mjs) · code · 1938 bytes

### 11-the-biro.mjs

11 · The biro.

[`notebook-chess/src/scenes/11-the-biro.mjs`](https://github.com/quirq-ai/project-films/blob/main/notebook-chess/src/scenes/11-the-biro.mjs) · code · 1839 bytes

### 12-close.mjs

12 · Close. The open's board returns on "Your move" (f1-seq-3, the club player's reply) and
sinks to a ghost; the name draws its outline on "Notebook" and fills; the page's own line
lands on "played"; the live address settles under it. No maker credit: neither the page nor
its files name one (SERIES.md, FACTS.md). Then stillness while the music resolves. Provides
a default export as the module's public entry.

[`notebook-chess/src/scenes/12-close.mjs`](https://github.com/quirq-ai/project-films/blob/main/notebook-chess/src/scenes/12-close.mjs) · code · 3750 bytes

### _nc.mjs

Shared by the Notebook Chess scenes. Captures (assets/captures, FACTS.md) come in two
shapes: full pages (1600 x 1000 at 1x, the @2x file 3200 wide) and the 2x move sequences,
which are clips of the page region x 300 to 1380, y 20 to 820 (1080 wide at 1x). mount()
crops either into a mount: CROP is in the image's 1x pixels, M is the mount on screen (x, y,
w; the height follows). X and Y map image pixels to screen pixels for callouts.

[`notebook-chess/src/scenes/_nc.mjs`](https://github.com/quirq-ai/project-films/blob/main/notebook-chess/src/scenes/_nc.mjs) · code · 3181 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
