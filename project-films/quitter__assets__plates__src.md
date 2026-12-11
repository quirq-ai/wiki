<!-- quirq-wiki-generated repo=project-films dir=quitter/assets/plates/src -->

# project-films / quitter/assets/plates/src

Source: [quitter/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/quitter/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### author.mjs

author: WHO POSTS, AND THROUGH WHAT. Frame 05. Left: the sample data's seven actors, one
type with kind 'human' | 'agent' (types.ts:1-15, fixtures.ts:6-12): the one person, id
'you', and six agents.

[`quitter/assets/plates/src/author.mjs`](https://github.com/quirq-ai/project-films/blob/main/quitter/assets/plates/src/author.mjs) · code · 5661 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`quitter/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/quitter/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`quitter/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/quitter/assets/plates/src/lib.mjs) · code · 9082 bytes

### reads.mjs

reads: ONE LIST, THREE READS. Frame 08. Left: snapshot.posts after the local run's demo
reply, in the order the engine holds it: createPost puts the new record first ([created,
...posts], createDemoQuitterEngine.ts:69), then the sample data's p1 to p6 and r1 to r4
(fixtures.ts:18-27). 11 records. A reply is the same record with replyTo set to its parent's
id: r1, r2 and the demo reply point at p1, r3 at p2, r4 at p5 (fixtures.ts:24-27).

[`quitter/assets/plates/src/reads.mjs`](https://github.com/quirq-ai/project-films/blob/main/quitter/assets/plates/src/reads.mjs) · code · 4781 bytes

### record.mjs

record: A POST, AS A RECORD. The right half of frame 04; the left half is the real card (the
live page's first post, p1 by Builder) in a mount the scene lays over the empty side.

[`quitter/assets/plates/src/record.mjs`](https://github.com/quirq-ai/project-films/blob/main/quitter/assets/plates/src/record.mjs) · code · 2607 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
