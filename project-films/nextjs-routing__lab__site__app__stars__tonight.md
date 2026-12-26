<!-- quirq-wiki-generated repo=project-films dir=nextjs-routing/lab/site/app/stars/tonight -->

# project-films / nextjs-routing/lab/site/app/stars/tonight

Source: [nextjs-routing/lab/site/app/stars/tonight](https://github.com/quirq-ai/project-films/tree/main/nextjs-routing/lab/site/app/stars/tonight) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### page.js

async function Up() { await connection(); // wait for a visitor: what is up depends on the
time const now = new Date(process.env.STARS_NOW ?? Date.now()); const up = SKY.map((c) => ({
...c, h: height(c.at, now) })).filter((c) => c.h > 0).sort((a, b) => b.h - a.h); return (
Notable exports: `Page`. Wired into a Next.js app (App Router or Next APIs).

[`nextjs-routing/lab/site/app/stars/tonight/page.js`](https://github.com/quirq-ai/project-films/blob/main/nextjs-routing/lab/site/app/stars/tonight/page.js) · code · 790 bytes

_Generated 2026-12-26 12:01 UTC from `main`._
