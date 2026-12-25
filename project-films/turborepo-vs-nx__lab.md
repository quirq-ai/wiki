<!-- quirq-wiki-generated repo=project-films dir=turborepo-vs-nx/lab -->

# project-films / turborepo-vs-nx/lab

Source: [turborepo-vs-nx/lab](https://github.com/quirq-ai/project-films/tree/main/turborepo-vs-nx/lab) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### all.mjs

const v = (d) => json(join(d, "package.json")).version; console.log(turbo ${sh(SCRATCH,
TURBO, ["--version", "--skip-infer"]).out.trim()}, nx ${v(NX)}, typescript ${v(TYPESCRIPT)},
node ${process.version.slice(1)}, npm ${NPM}, ${process.platform} ${process.arch});
console.log("twelve parts, two built at a time, each build works for 0.4 s; our own count of
bu.

[`turborepo-vs-nx/lab/all.mjs`](https://github.com/quirq-ai/project-films/blob/main/turborepo-vs-nx/lab/all.mjs) · code · 6837 bytes

### build.mjs

One part's build, run inside that part's folder. It does what a bundler does, in small: it
reads the part's code, copies in the finished code of every part it imports, works for 0.4
seconds, and writes dist/index.js. So the finished shop carries its own copy of the tax.

[`turborepo-vs-nx/lab/build.mjs`](https://github.com/quirq-ai/project-films/blob/main/turborepo-vs-nx/lab/build.mjs) · code · 1320 bytes

### make-shop.mjs

The example: an online shop made of twelve parts, each its own npm package. Made-up code, a
line or two per part. The tax is one number in one part, and it reaches six of the twelve. A
lamp that costs 100 before tax is 120 at 20 percent and 121 at 21. node make-shop.mjs
<folder> writes the parts, with no build tool in sight Notable exports: `makeShop`, `PARTS`,
`listOf`.

[`turborepo-vs-nx/lab/make-shop.mjs`](https://github.com/quirq-ai/project-films/blob/main/turborepo-vs-nx/lab/make-shop.mjs) · code · 3170 bytes

### out.txt

Txt file `out.txt`. The output of lab/run.sh on 16 Dec 2026: all.mjs (parts 1 to 6) at
10:57, then times.mjs (part 7) twice. The lines in square brackets were added by hand.

[`turborepo-vs-nx/lab/out.txt`](https://github.com/quirq-ai/project-films/blob/main/turborepo-vs-nx/lab/out.txt) · code · 14905 bytes

### run.mjs

The lab behind "Turborepo or Nx": the same shop, in two copies, one built by each tool.
Started by run.sh, which gives it a scratch HOME and closes the network. Every number the
film shows is printed here. Notable exports: `TURBO`, `NX`, `PNPM`, `TYPESCRIPT`, `SCRATCH`,
`REPS`, `NPM`, `json`, and 13 more.

[`turborepo-vs-nx/lab/run.mjs`](https://github.com/quirq-ai/project-films/blob/main/turborepo-vs-nx/lab/run.mjs) · code · 4527 bytes

### run.sh

The lab of "Turborepo or Nx". Uses copies of the two tools that are already on this machine
and downloads nothing: give it their places, it runs them in a scratch folder, with a
scratch HOME, with telemetry, cloud and update checks off, and with the network closed.
Shebang `#!/usr/bin/env bash`. Fails fast (`set -e`).

[`turborepo-vs-nx/lab/run.sh`](https://github.com/quirq-ai/project-films/blob/main/turborepo-vs-nx/lab/run.sh) · code · 1303 bytes

### times.mjs

How long each run takes: the middle one of several, the two tools taking turns. Nx is timed
twice, with its background helper (its default on a person's machine) and without (its
default in CI).

[`turborepo-vs-nx/lab/times.mjs`](https://github.com/quirq-ai/project-films/blob/main/turborepo-vs-nx/lab/times.mjs) · code · 2686 bytes

_Generated 2026-12-25 12:45 UTC from `main`._
