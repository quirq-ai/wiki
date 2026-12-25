<!-- quirq-wiki-generated repo=project-films dir=jepa/src/scenes -->

# project-films / jepa/src/scenes

Source: [jepa/src/scenes](https://github.com/quirq-ai/project-films/tree/main/jepa/src/scenes) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### 01-open.mjs

01 · What's behind the card? The film's photo, alone in the middle of the sheet: a window
with leaves, a table, a cup. A card lands on half of the cup. The photo moves over, the
question takes the other half of the sheet, and the viewer answers it in words before the
line does. Then the machine arrives and looks at the same photo. Photo, window, cup and card
stand where they will stand again in the last frame.

[`jepa/src/scenes/01-open.mjs`](https://github.com/quirq-ai/project-films/blob/main/jepa/src/scenes/01-open.mjs) · code · 3698 bytes

### 02-trap-and-robot.mjs

02 · A trap, and a robot at the end. The film in three small pictures, one for each chapter:
the covered photo, the map on which the dots fall into one spot (the lab's real dots, frame
10), and the arm over the cup. Each picture comes back as its chapter's main drawing.
Provides a default export as the module's public entry.

[`jepa/src/scenes/02-trap-and-robot.mjs`](https://github.com/quirq-ai/project-films/blob/main/jepa/src/scenes/02-trap-and-robot.mjs) · code · 4586 bytes

### 04-answer-key.mjs

04 · The picture is its own answer key. The game, twice: the card covers a piece of the
photo, and a bigger card covers the last picture of a clip. On "answer key" both cards turn
to glass: what they hid is the answer, and it was there all along. So nobody has to label
anything. Provides a default export as the module's public entry.

[`jepa/src/scenes/04-answer-key.mjs`](https://github.com/quirq-ai/project-films/blob/main/jepa/src/scenes/04-answer-key.mjs) · code · 5468 bytes

### 05-every-leaf.mjs

05 · Nobody can guess every leaf. The lab's own drawing machine (lab/toy.py, version
"draw"): the two pictures it saw, what came next, and what it drew, all from lab/data.json.
The engraved room turns into the same room in 32 by 32 pixels, the drawing comes out row by
row (the HUD counts its 1,024 pixels), and the window comes out as one grey: the average of
every leaf it could be. Provides a default export as the module's public entry.

[`jepa/src/scenes/05-every-leaf.mjs`](https://github.com/quirq-ai/project-films/blob/main/jepa/src/scenes/05-every-leaf.mjs) · code · 7258 bytes

### 06-description.mjs

06 · So ask for a description. Close on the left half of the bench: the helper looks at the
whole photo, the hidden piece is marked where the card will lie, and eight numbers come out
on a card of the same size. The cup goes in; the leaves are struck. Provides a default
export as the module's public entry.

[`jepa/src/scenes/06-description.mjs`](https://github.com/quirq-ai/project-films/blob/main/jepa/src/scenes/06-description.mjs) · code · 4165 bytes

### 07-jepa.mjs

07 · Guess the list, draw nothing. The camera steps back: across the bench the machine sees
the same photo with the card on, and guesses the helper's list. The gaps between the two
lists are the score. Then the name, what it stands for, and how the two ways compared on
real photos. Provides a default export as the module's public entry.

[`jepa/src/scenes/07-jepa.mjs`](https://github.com/quirq-ai/project-films/blob/main/jepa/src/scenes/07-jepa.mjs) · code · 5984 bytes

### 09-helper-is-machine.mjs

09 · The helper is the machine itself. The two machines of the bench, bigger. On "the
machine itself" the helper turns round, walks behind the lists and stands exactly where the
machine stands: one machine, which writes the answer and makes the guess. Three different
photos take its old place, one list comes out for all of them, and the guess is always
right. Provides a default export as the module's public entry.

[`jepa/src/scenes/09-helper-is-machine.mjs`](https://github.com/quirq-ai/project-films/blob/main/jepa/src/scenes/09-helper-is-machine.mjs) · code · 7974 bytes

### 10-collapse.mjs

10 · A perfect score for knowing nothing. The lab's version with no guard, seed 0, on one
clock: 312 pictures as dots on the map, its error curve, and what it writes for three
pictures. From round 0 to 1,200 every dot, every point of the curve and every number is the
run's own. The map stays in this place for frames 12 and 13. Provides a default export as
the module's public entry.

[`jepa/src/scenes/10-collapse.mjs`](https://github.com/quirq-ai/project-films/blob/main/jepa/src/scenes/10-collapse.mjs) · code · 9843 bytes

### 11-slow-copy.mjs

11 · Guard one: a slow copy. The machine as it was, round after round, fading into the past;
all those selves run together into the helper, which is never corrected itself, only
averaged. At the right, what happens when the copy stops being slow, and the paper that does
without one. Provides a default export as the module's public entry.

[`jepa/src/scenes/11-slow-copy.mjs`](https://github.com/quirq-ai/project-films/blob/main/jepa/src/scenes/11-slow-copy.mjs) · code · 8127 bytes

### 12-round-cloud.mjs

12 · Guard two: a round cloud. The same map, still fallen into its one spot, as no guard
left it. Under the new guard the lab's dots end all over the map instead: one tight spot for
each place of the cup and one for no cup, 26 in all. The guard checks the cloud from many
sides: each shadow of the dots (filled, the real one) should fit the same bell (line). At
the right, what it does without. Provides a default export as the module's public entry.

[`jepa/src/scenes/12-round-cloud.mjs`](https://github.com/quirq-ai/project-films/blob/main/jepa/src/scenes/12-round-cloud.mjs) · code · 8377 bytes

### 13-worse-is-better.mjs

13 · A worse score that finds the cup. The same map: the slow copy's real dots, nearly one
spot at round 100, open into an arc. Its 25 places stand on it in order, far left to far
right. All three errors on one scale, so that "hundreds of times worse" is a length. Then
the cup slides in a toy picture and the ring follows it along the arc. Provides a default
export as the module's public entry.

[`jepa/src/scenes/13-worse-is-better.mjs`](https://github.com/quirq-ai/project-films/blob/main/jepa/src/scenes/13-worse-is-better.mjs) · code · 9209 bytes

### 15-expects.mjs

15 · It expects what comes next. The lab's long clip (lab/more.json), picture by picture:
the cup slides, jumps back twelve places, stands, then every leaf changes each time. The pen
draws the error of every guess on one straight scale. The dashed cup stands where the guess
points to: the run read that out too. When the cup jumps to place 2, the guess still points
to place 15. Provides a default export as the module's public entry.

[`jepa/src/scenes/15-expects.mjs`](https://github.com/quirq-ai/project-films/blob/main/jepa/src/scenes/15-expects.mjs) · code · 8254 bytes

### 16-push.mjs

16 · Add a push. The same room, wider, with an arm on the table. First the question: if the
arm nudges the cup by this much, what will the next picture mean? The machine answers with
the card, and only then does the arm make the push: the cup slides into the dashed place.
Provides a default export as the module's public entry.

[`jepa/src/scenes/16-push.mjs`](https://github.com/quirq-ai/project-films/blob/main/jepa/src/scenes/16-push.mjs) · code · 8617 bytes

### 17-plan.mjs

17 · Try the moves in its head. The lab's planner (lab/toy.py): a cup at place 3, a goal at
place 20, and its first 300 tries of six pushes, every one a line. At the right, how far
from the goal each try ends in the machine's own numbers. Then the same 300 tries through
the collapsed one: in its numbers every one of them ends at the goal. Provides a default
export as the module's public entry.

[`jepa/src/scenes/17-plan.mjs`](https://github.com/quirq-ai/project-films/blob/main/jepa/src/scenes/17-plan.mjs) · code · 9885 bytes

### 18-real-arm.mjs

18 · A real arm, a real cup. The arm of frame 16 picks the cup up and puts it in the dashed
place; the published score fills in, ten tries in each of two labs. Then two clocks start
together and run at one speed, a full turn being four minutes: one stops after sixteen
seconds, and the viewer waits for the other. The 2026 figure stands under them, with its own
card named. Provides a default export as the module's public entry.

[`jepa/src/scenes/18-real-arm.mjs`](https://github.com/quirq-ai/project-films/blob/main/jepa/src/scenes/18-real-arm.mjs) · code · 9840 bytes

### 19-motion-photos.mjs

19 · Motion yes, photos no. The published comparison, one test for all four models: the same
four names in two lists, each sorted by its own score, on one scale. JEPA stands at the top
of the first and at the bottom of the second. Provides a default export as the module's
public entry.

[`jepa/src/scenes/19-motion-photos.mjs`](https://github.com/quirq-ai/project-films/blob/main/jepa/src/scenes/19-motion-photos.mjs) · code · 6146 bytes

### 20-close.mjs

20 · It guesses what it means. Dawn, and the first frame again: the same photo, the same
card, the same question, all in the same places. The card leaves the way it came. Under it
there is no cup: there are the film's eight numbers. Then where to read more, and stillness.
Provides a default export as the module's public entry.

[`jepa/src/scenes/20-close.mjs`](https://github.com/quirq-ai/project-films/blob/main/jepa/src/scenes/20-close.mjs) · code · 3386 bytes

### _bench-arm.mjs

The room of frames 16 and 18, seen wider: the same window, table and cup, and a robot arm
standing on the table to the left of them. The photo is 46 units wide, from x = -14 to 32,
and 32 high. Notable exports: `wide`, `WIDE`.

[`jepa/src/scenes/_bench-arm.mjs`](https://github.com/quirq-ai/project-films/blob/main/jepa/src/scenes/_bench-arm.mjs) · code · 1484 bytes

### _bench.mjs

The bench of frames 06, 07 and 09: two photos of the same cup, two machines, two lists that
meet in the middle. Left, the helper sees the whole photo; right, the machine sees it with
the card on. 06 stands close to the left half, 07 steps back to the whole bench (one camera
move).

[`jepa/src/scenes/_bench.mjs`](https://github.com/quirq-ai/project-films/blob/main/jepa/src/scenes/_bench.mjs) · code · 3781 bytes

### _close.mjs

The last row of every writings film: where to read more, where the essays' source lives, and
who wrote them. The same words, place and look in all of them, so do not restyle it. In the
closing scene (git/src/scenes/21-close.mjs is the pattern): import { closeCss, closeHtml }
from "./_close.mjs"; css: `${closeCss("#s21")} ...` the row sits at y 690, the credit at y
796 html: `.

[`jepa/src/scenes/_close.mjs`](https://github.com/quirq-ai/project-films/blob/main/jepa/src/scenes/_close.mjs) · code · 3239 bytes

### _home.mjs

Where the film's photo lives. Frames 01 and 20 hold it at exactly this place and size, so
that the last frame is the first one, with the card lifted. x, y: the picture's corner; u:
pixels a unit. Notable exports: `HOME`.

[`jepa/src/scenes/_home.mjs`](https://github.com/quirq-ai/project-films/blob/main/jepa/src/scenes/_home.mjs) · code · 249 bytes

### _kit.mjs

What the scenes share: the photo print, the card, the list of eight numbers, the machine.
The same four things in every frame, always drawn the same way. See the CSS for their
colours: the accent belongs to what is hidden and to the guess about it. Notable exports:
`print`, `card`, `list`, `machine`, `num`, `kitCss`, `drawable`, `cupCard`, and 4 more.

[`jepa/src/scenes/_kit.mjs`](https://github.com/quirq-ai/project-films/blob/main/jepa/src/scenes/_kit.mjs) · code · 6937 bytes

### _map.mjs

The map of descriptions (assets/plates/src/map-geo.mjs) with the lab's real dots on it. It
stands in one place in frames 10, 12 and 13, so the viewer sees one map fall to a spot and
open again. Notable exports: `MAP`, `map`, `onMap`, `dotsSvg`, `dotCss`, `runAttr`.

[`jepa/src/scenes/_map.mjs`](https://github.com/quirq-ai/project-films/blob/main/jepa/src/scenes/_map.mjs) · code · 1515 bytes

### _toy.mjs

The lab's own data, and how its 32 by 32 pictures are printed: each pixel is a square of
ink, the darker the bigger. Nothing is drawn by hand here; every square is a value in
lab/data.json. Notable exports: `rows`, `pic`, `DATA`, `MORE`, `inWindow`, `pixCss`.

[`jepa/src/scenes/_toy.mjs`](https://github.com/quirq-ai/project-films/blob/main/jepa/src/scenes/_toy.mjs) · code · 2113 bytes

_Generated 2026-12-25 12:45 UTC from `main`._
