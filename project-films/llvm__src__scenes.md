<!-- quirq-wiki-generated repo=project-films dir=llvm/src/scenes -->

# project-films / llvm/src/scenes

Source: [llvm/src/scenes](https://github.com/quirq-ai/project-films/tree/main/llvm/src/scenes) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### 01-open.mjs

01 · Six lines a chip can't read. The lab's file (lab/out.txt, step 1), the thousand numbers
it adds up and the answer it gives, beside the chip that does the adding. One line of it
tries the chip's mouth on "read" and is turned away; the question lands on the chip on
"how". Provides a default export as the module's public entry.

[`llvm/src/scenes/01-open.mjs`](https://github.com/quirq-ai/project-films/blob/main/llvm/src/scenes/01-open.mjs) · code · 4342 bytes

### 02-bytes.mjs

02 · Four bytes it can read. The same chip: the line of code leaves the rail, the four bytes
of `add w8, w10, w8` (lab/out.txt, step 9, offset 0x90) take its place, and the window does
what they say. Then the camera draws back to the whole film in one drawing: the chain of
forms from the six lines to the bytes (chain.mjs). The close comes back to it. Provides a
default export as the module's public entry.

[`llvm/src/scenes/02-bytes.mjs`](https://github.com/quirq-ai/project-films/blob/main/llvm/src/scenes/02-bytes.mjs) · code · 7496 bytes

### 04-words.mjs

04 · Cut into forty-one words. The file's 97 characters, spaces and line ends included,
leave their six lines on "row" and stand in one; on "cut" the row is cut where clang's lexer
cut it, and the 41 pieces (lab/out.txt, step 2) come back to their lines, each in the shape
of its kind. Provides a default export as the module's public entry.

[`llvm/src/scenes/04-words.mjs`](https://github.com/quirq-ai/project-films/blob/main/llvm/src/scenes/04-words.mjs) · code · 10101 bytes

### 05-tree.mjs

05 · A tree says what belongs where. The 41 words stand in a row, and the row cannot say
whether the adding is in the loop or after it. On "go" 23 of them fly to their place in
clang's tree (tree.mjs, lab/out.txt step 3), the 18 signs and types fade, and six reads
appear that nobody wrote. The += and all it needs then hang from the loop in the accent.
Provides a default export as the module's public entry.

[`llvm/src/scenes/05-tree.mjs`](https://github.com/quirq-ai/project-films/blob/main/llvm/src/scenes/05-tree.mjs) · code · 8044 bytes

### 06-list.mjs

06 · A list of thirty-three steps. The tree steps aside (a chip cannot take three branches
at once); an empty form of 33 rows shows what a chip can follow: one row, the next,
sometimes back. On "becomes" the tree is poured into the form: clang's first list, whole and
unedited but for the notes at the ends of lines (lab/out.txt, step 4). Six words of the tree
fly to the row they became. Provides a default export as the module's public entry.

[`llvm/src/scenes/06-list.mjs`](https://github.com/quirq-ai/project-films/blob/main/llvm/src/scenes/06-list.mjs) · code · 9567 bytes

### 07-tools.mjs

07 · One list for many languages. First why no chip knows these steps: one of the 33 goes to
two real chips and is turned away at both. Then three languages, each through its own
compiler, come out as the same kind of list (three real lines each, lab/out.txt step 13).
The tools hang on one wall, built once and shared (tools.mjs), and the frame round the lists
and the tools is LLVM. Provides a default export as the module's public entry.

[`llvm/src/scenes/07-tools.mjs`](https://github.com/quirq-ai/project-films/blob/main/llvm/src/scenes/07-tools.mjs) · code · 10471 bytes

### 09-trips.mjs

09 · Nine trips to memory for one number. The 33 steps stand by the cabinet. The part that
runs once for every number (17 of them) opens up, a pointer walks down it for the fifth
number, and every load and store is a trip to a real drawer: nine lanes, from lab/out.txt
step 4. Then all but one fade: only the fifth trip is for the number itself. Provides a
default export as the module's public entry.

[`llvm/src/scenes/09-trips.mjs`](https://github.com/quirq-ai/project-films/blob/main/llvm/src/scenes/09-trips.mjs) · code · 10350 bytes

### 10-passes.mjs

10 · A hundred passes, twelve steps left. Above, the 123 pass runs in their real order
(lab/order.txt): tall where the run changed sum, short where it found nothing. Below, the
list goes down as it really did, in two moves: run 7, SimplifyCFG, takes two idle jumps (33
to 31), then run 8, SROA, sees that a, n, s and i need no memory and leaves twelve. The
31-step list is lab/after7.txt; the twelve are step 7 of lab/out.txt.

[`llvm/src/scenes/10-passes.mjs`](https://github.com/quirq-ai/project-films/blob/main/llvm/src/scenes/10-passes.mjs) · code · 15140 bytes

### 11-stuck.mjs

11 · Stuck at one number a tick. The stopwatch and the field of 1,000 cells (_watch.mjs).
First the gain: 589 billionths of a second without rewrites, 255 with the twelve steps (lab
step 12). Then why it stops there: a chain of sums, each needing the one before, one per
tick of the chip's clock (0.246 ns). The run starts on "Each" and takes 254.9 ns, 4.25 s of
film at 60 ns a second. Provides a default export as the module's public entry.

[`llvm/src/scenes/11-stuck.mjs`](https://github.com/quirq-ai/project-films/blob/main/llvm/src/scenes/11-stuck.mjs) · code · 9119 bytes

### 12-sixteen.mjs

12 · A longer list, six times faster. Run 95 of the 123, LoopVectorize, makes the list
longer: 16 steps to 57 (lab/before95.txt, after95.txt), tidied to 46 by the runs after it
(lab step 8). Four of them add four totals each, so the field fills sixteen cells at a time:
one total per row. Same watch, same speed as frame 11: 41.9 ns, 0.7 s of film.

[`llvm/src/scenes/12-sixteen.mjs`](https://github.com/quirq-ai/project-films/blob/main/llvm/src/scenes/12-sixteen.mjs) · code · 15467 bytes

### 13-one-rule.mjs

13 · Change anything except the answer. Three moves. The file asks for one total; the
finished list keeps sixteen (worked out in frame 12). It's allowed, because the same
thousand whole numbers give the same total in any order: three fields fill at one pace in
three orders, with totals that differ on the way and end alike.

[`llvm/src/scenes/13-one-rule.mjs`](https://github.com/quirq-ai/project-films/blob/main/llvm/src/scenes/13-one-rule.mjs) · code · 11716 bytes

### 14-says-no.mjs

14 · Where the rule says no. The same loop with decimals (lab step 11). Each sum is rounded,
so the order shows in the last digits: one sum is worked out exactly (lab/decimals.py) and
the two answers are the C program's own (lab step 12). So the sixteen totals are off, and
the chain of frame 11 is back. Same watch, same speed: 531.4 ns is 8.86 s of film, from
"Decimals" almost to the end. Provides a default export as the module's public entry.

[`llvm/src/scenes/14-says-no.mjs`](https://github.com/quirq-ai/project-films/blob/main/llvm/src/scenes/14-says-no.mjs) · code · 15285 bytes

### 16-real-instructions.mjs

16 · Instructions this chip really has. The finished list (lab step 8, 46 steps) in front of
this chip with its window open. Its last block, the loop that adds one number at a time,
comes close: eight steps, four instructions of this chip (lab step 9). Then the same step
for another chip: the same file compiled with -target x86_64 (lab step 10), where one
instruction reads and adds. Provides a default export as the module's public entry.

[`llvm/src/scenes/16-real-instructions.mjs`](https://github.com/quirq-ai/project-films/blob/main/llvm/src/scenes/16-real-instructions.mjs) · code · 10348 bytes

### 17-places.mjs

17 · Forty names, fourteen places. The forty named values of the finished list (lab step 8)
hang on their lines; the chip has 63 numbered places (places.mjs). Who lives where was read
from the 41 instructions of lab step 9, by hand: 27 of the names get a place, and 13 (tests,
addresses and counters) end up inside another instruction. Several values use one place, one
after another; they are listed in the order the running code writes them.

[`llvm/src/scenes/17-places.mjs`](https://github.com/quirq-ai/project-films/blob/main/llvm/src/scenes/17-places.mjs) · code · 10681 bytes

### 18-bytes.mjs

18 · 164 bytes. One instruction, `add w8, w10, w8`, becomes one number: its 32 bits are
split into the fields of the chip's own format (ADD, shifted register) and worked out here
from the four bytes in the file. Then all 41 instructions as they lie in the file (lab step
9), four bytes each, sixteen to a row, with the four of frame 02 found again at offset 0x90.
Provides a default export as the module's public entry.

[`llvm/src/scenes/18-bytes.mjs`](https://github.com/quirq-ai/project-films/blob/main/llvm/src/scenes/18-bytes.mjs) · code · 11959 bytes

### 19-only-bytes.mjs

19 · Only bytes are left. Dawn, and the question again: the line of code tries the chip's
door as in frame 01 and is turned away. "It doesn't": the gap between your lines and the
chip fills with every form the film has shown (chain.mjs, first drawn in frame 02), each
with the count the HUD gave it. The line they all stand on is the answer. Then only the
bytes are left lit. Provides a default export as the module's public entry.

[`llvm/src/scenes/19-only-bytes.mjs`](https://github.com/quirq-ai/project-films/blob/main/llvm/src/scenes/19-only-bytes.mjs) · code · 8914 bytes

### _close.mjs

The last row of every writings film: where to read more, where the essays' source lives, and
who wrote them. The same words, place and look in all of them, so do not restyle it. In the
closing scene (git/src/scenes/21-close.mjs is the pattern): import { closeCss, closeHtml }
from "./_close.mjs"; css: `${closeCss("#s21")} ...` the row sits at y 690, the credit at y
796 html: `.

[`llvm/src/scenes/_close.mjs`](https://github.com/quirq-ai/project-films/blob/main/llvm/src/scenes/_close.mjs) · code · 3239 bytes

### _code.mjs

The file sum.c as the film shows it: the lab's six lines, character for character, on a
sheet with line numbers. Each line and each word has an id, so a scene can move or mark it.
Notable exports: `codeCss`, `codeHtml`.

[`llvm/src/scenes/_code.mjs`](https://github.com/quirq-ai/project-films/blob/main/llvm/src/scenes/_code.mjs) · code · 1863 bytes

### _lab.mjs

The lab's own output, read once and handed to the scenes and the plates, so that nothing on
screen is retyped. Everything comes out of lab/out.txt (Apple clang 17.0.0, arm64, this
Mac). The counts are asserted here: if the lab is run again and changes, the build stops.
Notable exports: `bare`, `FILE`, `WORDS`, `SECOND`, `FIRST`, `TWELVE`, `LAST`, `TRIPS`, and
16 more.

[`llvm/src/scenes/_lab.mjs`](https://github.com/quirq-ai/project-films/blob/main/llvm/src/scenes/_lab.mjs) · code · 8661 bytes

### _list.mjs

A list of steps as the film shows it: every line from the lab, numbered, on one sheet. Rows
are absolutely placed, so that a scene can strike them, move them or fill them one at a
time. Notable exports: `rowsOf`, `listCss`, `listHtml`.

[`llvm/src/scenes/_list.mjs`](https://github.com/quirq-ai/project-films/blob/main/llvm/src/scenes/_list.mjs) · code · 1701 bytes

### _memory.mjs

The nine trips, as frames 09 and 10 draw them: where each one goes in the cabinet
(memory.mjs), which way the value travels, and what it is when the fifth number is added (1
+ 2 + 3 + 4 = 10 so far, so s goes from 10 to 15 and i from 4 to 5; the numbers are 1 to
1,000). Notable exports: `M`, `LEFT`, `LANES`, `end`, `lane`, `valuesCss`, `valuesHtml`.

[`llvm/src/scenes/_memory.mjs`](https://github.com/quirq-ai/project-films/blob/main/llvm/src/scenes/_memory.mjs) · code · 2999 bytes

### _mount.mjs

Placement and labels shared by the scenes. PL: a 1600x1000 plate at 0.9; its y 40 sits at
screen y 150, its y 850 at 879. Notable exports: `PL`, `mount`, `box`, `at`, `run`,
`keyedCss`, `inkCss`.

[`llvm/src/scenes/_mount.mjs`](https://github.com/quirq-ai/project-films/blob/main/llvm/src/scenes/_mount.mjs) · code · 1489 bytes

### _row.mjs

The 41 words standing in one row, as frame 05 finds them: 22px type, each on its own tile.
Notable exports: `ROW`, `TILES`.

[`llvm/src/scenes/_row.mjs`](https://github.com/quirq-ai/project-films/blob/main/llvm/src/scenes/_row.mjs) · code · 435 bytes

### _strip.mjs

The strip of the 123 pass runs, as frame 10 draws it: tall where the run changed sum.
Notable exports: `ST`, `tx`, `stripCss`, `stripSvg`.

[`llvm/src/scenes/_strip.mjs`](https://github.com/quirq-ai/project-films/blob/main/llvm/src/scenes/_strip.mjs) · code · 1046 bytes

### _term.mjs

Typeset terminal and code cards (from the xo-claude-plugin film). Their text is copied
character for character from the LOCAL RUN on this Mac (FACTS.md "Local run", "Tests"); "…"
marks whole lines left out (STORYBOARD.md says which). Notable exports: `termCard`,
`termCss`, `bar`.

[`llvm/src/scenes/_term.mjs`](https://github.com/quirq-ai/project-films/blob/main/llvm/src/scenes/_term.mjs) · code · 2694 bytes

### _watch.mjs

The stage of frames 11, 12 and 14: one stopwatch (watch.mjs) and one field of exactly 1,000
cells, 16 rows by 62 columns and 8 more. The hand turns at the same speed in all three: 60
billionths of a second for every second of film, about 17 million times slower than the
chip. Each scene works the hand, the readout, the field and the total out from one clock.
Notable exports: `M`, `C`, `FIELD`, `watchCss`, `watchHtml`.

[`llvm/src/scenes/_watch.mjs`](https://github.com/quirq-ai/project-films/blob/main/llvm/src/scenes/_watch.mjs) · code · 4612 bytes

_Generated 2026-12-20 11:20 UTC from `main`._
