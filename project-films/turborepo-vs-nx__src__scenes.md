<!-- quirq-wiki-generated repo=project-films dir=turborepo-vs-nx/src/scenes -->

# project-films / turborepo-vs-nx/src/scenes

Source: [turborepo-vs-nx/src/scenes](https://github.com/quirq-ai/project-films/tree/main/turborepo-vs-nx/src/scenes) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### 01-the-same-promise.mjs

const p = "s01"; export default { id: "01", css: `${stageCss("#s01")} html(ctx) { return
`${town(ctx, p, { smoke: REACHED, lit: REACHED, reach: REACHED, blue: CHANGE, over: vane(p)
})} TurborepoNx Provides a default export as the module's public entry.

[`turborepo-vs-nx/src/scenes/01-the-same-promise.mjs`](https://github.com/quirq-ai/project-films/blob/main/turborepo-vs-nx/src/scenes/01-the-same-promise.mjs) · code · 3929 bytes

### 02-twelve-parts.mjs

const p = "s02"; the twelve, counted from the shop down const ORDER = [...IDS].sort((a, b)
=> HOUSE[b].row - HOUSE[a].row || HOUSE[a].x - HOUSE[b].x); const COUNT = ORDER.map((id, i)
=> { const h = HOUSE[id], y = h.ridge - 17; return ${i + 1}; }).join(""); const { x, y, w, h
} = PAGE; const PAPER = ` export constTAX = 20;`; const B = BOX; const CRATE = ` tax
Provides a default export as the module's public entry.

[`turborepo-vs-nx/src/scenes/02-twelve-parts.mjs`](https://github.com/quirq-ai/project-films/blob/main/turborepo-vs-nx/src/scenes/02-twelve-parts.mjs) · code · 7805 bytes

### 03-the-tax-goes-up.mjs

const p = "s03"; export default { id: "03", css: `${stageCss("#s03")} html(ctx) { return
`${ctx.fig(2, "A SHOP, DRAWN AS A TOWN")}The tax goes up ${town(ctx, p, { reach: ["tax"],
pick: ["tax"], flag: 20 })}${tag(p, 120)} taxpackages/tax/src/index.jsexport const TAX =
;2021 Provides a default export as the module's public entry.

[`turborepo-vs-nx/src/scenes/03-the-tax-goes-up.mjs`](https://github.com/quirq-ai/project-films/blob/main/turborepo-vs-nx/src/scenes/03-the-tax-goes-up.mjs) · code · 4276 bytes

### 05-build-once.mjs

const p = "s05"; Both tools get the same card: the same size, the same type, the same rows,
at the same moment. const card = (id, x, name, ver, again) => `${name}${ver} first time0
built Provides a default export as the module's public entry.

[`turborepo-vs-nx/src/scenes/05-build-once.mjs`](https://github.com/quirq-ai/project-films/blob/main/turborepo-vs-nx/src/scenes/05-build-once.mjs) · code · 3007 bytes

### 06-six-of-twelve.mjs

const p = "s06"; const row = (ids, cls) => ids.map((id, i) => ${id}).join(""); export
default { id: "06", css: `${stageCss("#s06")} html(ctx) { return `${ctx.fig(4, "LOCAL
RUN")}Six of twelve ${town(ctx, p, { reach: REACHED, copies: true, blue: CHANGE, flag: 20
})}${tag(p, 120)}${mem(p, 0)} 0reached by the tax${row(REACHED, "rr")} 0never needed
it${row(OTHER Provides a default export as the module's public entry.

[`turborepo-vs-nx/src/scenes/06-six-of-twelve.mjs`](https://github.com/quirq-ai/project-films/blob/main/turborepo-vs-nx/src/scenes/06-six-of-twelve.mjs) · code · 3776 bytes

### 07-both-keep-the-promise.mjs

const p = "s07"; export default { id: "07", css: `${stageCss("#s07")} html(ctx) { return
`${ctx.fig(5, "LOCAL RUN")}Both keep the promise ${town(ctx, p, { smoke: REACHED, lit:
REACHED, reach: REACHED, copies: true, blue: CHANGE, flag: 21 })}${tag(p, 120)}${mem(p, 0)}
${note(p, "n1", "THE MIDDLE OF SEVEN RUNS ON THIS MAC.REAL BUILDS TAKE LONGER,AND THE GAP MA
Provides a default export as the module's public entry.

[`turborepo-vs-nx/src/scenes/07-both-keep-the-promise.mjs`](https://github.com/quirq-ai/project-films/blob/main/turborepo-vs-nx/src/scenes/07-both-keep-the-promise.mjs) · code · 2731 bytes

### 09-which-part-uses-which.mjs

const p = "s09"; where each mark comes from: its house in the town const FROM = IDS.map((id)
=> { const m = mark(id), h = HOUSE[id]; return [id, Math.round(h.x - m.x), Math.round(h.y -
m.y)].join(":"); }).join(" "); export default { id: "09", css: stageCss("#s09") +
sheetCss("#s09"), html(ctx) { return `${ctx.fig(6, "TWO LAYERS: THE GROUND, AND A MAP OF
IT") Provides a default export as the module's public entry.

[`turborepo-vs-nx/src/scenes/09-which-part-uses-which.mjs`](https://github.com/quirq-ai/project-films/blob/main/turborepo-vs-nx/src/scenes/09-which-part-uses-which.mjs) · code · 2786 bytes

### 10-turborepo-reads-the-lists.mjs

const p = "s10"; export const LISTED = [["l1", '"dependencies": {'], ["l2", ' "@shop/tax":
"*",'], ["l3", ' "@shop/money": "*"'], ["l4", "}"]]; export const CODE = [["c1", 'import {
TAX } from "@shop/tax";'], ["c2", 'import { money } from "@shop/money";'], ["c3", "export
function price(cents) {"]]; export default { id: "10", css: ${stageCss("#s10")}${sheetCs
Notable exports: `LISTED`, `CODE`.

[`turborepo-vs-nx/src/scenes/10-turborepo-reads-the-lists.mjs`](https://github.com/quirq-ai/project-films/blob/main/turborepo-vs-nx/src/scenes/10-turborepo-reads-the-lists.mjs) · code · 2483 bytes

### 11-nx-opens-the-code.mjs

const p = "s11"; export default { id: "11", css:
`${stageCss("#s11")}${sheetCss("#s11")}${frontCss("#s11")} html(ctx) { return `${ctx.fig(8,
"PRICE, ITS LIST AND ITS CODE")}Nx opens the code${mem(p, 0)} ${front(ctx, p, { list:
LISTED, code: CODE, over: under(p, "u2", "list", 1, 2, 18, "ui") + under(p, "u3", "list", 2,
2, 19, "ui") + under(p, "v1", "code", 0 Provides a default export as the module's public

[`turborepo-vs-nx/src/scenes/11-nx-opens-the-code.mjs`](https://github.com/quirq-ai/project-films/blob/main/turborepo-vs-nx/src/scenes/11-nx-opens-the-code.mjs) · code · 2226 bytes

### 12-one-line-is-missing.mjs

const p = "s12"; const FIVE = ["price", "product", "cart", "receipt", "shop"]; export
default { id: "12", css: `${stageCss("#s12")}${sheetCss("#s12")}${frontCss("#s12")}
html(ctx) { const y = ROW.list[1]; return `${ctx.fig(9, "LOCAL RUN")}One line is missing
${town(ctx, p, { smoke: FIVE, lit: FIVE, copies: true, lists: true, flag: 20 })}${tag(p,
120)}${mem(p Provides a default export as the module's public entry.

[`turborepo-vs-nx/src/scenes/12-one-line-is-missing.mjs`](https://github.com/quirq-ai/project-films/blob/main/turborepo-vs-nx/src/scenes/12-one-line-is-missing.mjs) · code · 2657 bytes

### 13-built-and-still-120.mjs

const p = "s13"; const MISSING = inked(PATHS.find((q) => q.key === "tax-price")); export
default { id: "13", css: `${stageCss("#s13")}${sheetCss("#s13")} html(ctx) { return
`${ctx.fig(10, "LOCAL RUN")}Built, and still 120 ${town(ctx, p, { smoke: ["tax"], lit:
["tax"], reach: REACHED, copies: true, lists: true, blue: CHANGE, flag: 20 })}${tag(p,
120)}${mem(p Provides a default export as the module's public entry.

[`turborepo-vs-nx/src/scenes/13-built-and-still-120.mjs`](https://github.com/quirq-ai/project-films/blob/main/turborepo-vs-nx/src/scenes/13-built-and-still-120.mjs) · code · 2958 bytes

### 14-nx-found-the-path.mjs

const p = "s14"; export default { id: "14", css: stageCss("#s14") + sheetCss("#s14"),
html(ctx) { return `${ctx.fig(11, "LOCAL RUN")}Nx found the path ${town(ctx, p, { smoke:
REACHED, lit: REACHED, reach: REACHED, copies: true, lists: true, blue: CHANGE, flag: 21
})}${tag(p, 120)}${mem(p, 0)} ${last(p, "Nx read the output from the cache\ninstead of
running t Provides a default export as the module's public entry.

[`turborepo-vs-nx/src/scenes/14-nx-found-the-path.mjs`](https://github.com/quirq-ai/project-films/blob/main/turborepo-vs-nx/src/scenes/14-nx-found-the-path.mjs) · code · 2074 bytes

### 16-told-less.mjs

const p = "s16"; Nx's setting, one character to a piece of type. "^src" is the piece that
falls out, and its comma with it. const at = (i) => STICK.x + i * CELL, { own: OWN, deps:
DEPS } = PIECE; const type = (c, i) => c === " " ? `` : = DEPS[0] && i ${c === '"' ?
"&quot;" : c}; const pieces = [...LINE].map((c, i) => [i, type(c, i)]), inside = (i) => i >=
DE Provides a default export as the module's public entry.

[`turborepo-vs-nx/src/scenes/16-told-less.mjs`](https://github.com/quirq-ai/project-films/blob/main/turborepo-vs-nx/src/scenes/16-told-less.mjs) · code · 7338 bytes

### 17-the-wrong-answer-is-faster.mjs

const p = "s17"; const HALF = SEC.x + (5.7 / 2) * SEC.px; export default { id: "17", css:
`${stageCss("#s17")} html(ctx) { return `${ctx.fig(13, "LOCAL RUN, THE MIDDLE OF SEVEN")}The
wrong answer is faster ${town(ctx, p, { smoke: ["tax"], lit: ["tax"], reach: REACHED,
copies: true, lists: true, blue: CHANGE, flag: 21 })}${tag(p, 120)}${mem(p, 11)}${should(p)
Provides a default export as the module's public entry.

[`turborepo-vs-nx/src/scenes/17-the-wrong-answer-is-faster.mjs`](https://github.com/quirq-ai/project-films/blob/main/turborepo-vs-nx/src/scenes/17-the-wrong-answer-is-faster.mjs) · code · 3096 bytes

### 18-change-the-bottom.mjs

const p = "s18"; What ran has a check; what was skipped has an empty place where a check
would be. const crate = (i) => ``; export default { id: "18", css: `${stageCss("#s18")}
html(ctx) { return `${ctx.fig(14, "THE TEST")}Try this once ${town(ctx, p, { smoke: REACHED,
lit: REACHED, reach: REACHED, copies: true, lists: true, blue: CHANGE, flag: 21 })}${tag(p
Provides a default export as the module's public entry.

[`turborepo-vs-nx/src/scenes/18-change-the-bottom.mjs`](https://github.com/quirq-ai/project-films/blob/main/turborepo-vs-nx/src/scenes/18-change-the-bottom.mjs) · code · 7464 bytes

### 19-can-your-lists.mjs

const p = "s19"; The half of the project that is Java here: the six houses on the right of
the hill. const JAVA = ["colors", "dates", "button", "calendar", "receipt", "delivery"];
Every part's list, larger than life, pinned on its door. const big = (id) => { const { door:
[x, y, w, h] } = parts(id), cx = Math.round(x + w / 2), cy = Math.round(y + h * 0.5); r
Provides a default export as the module's public entry.

[`turborepo-vs-nx/src/scenes/19-can-your-lists.mjs`](https://github.com/quirq-ai/project-films/blob/main/turborepo-vs-nx/src/scenes/19-can-your-lists.mjs) · code · 7161 bytes

### 20-trust-or-look.mjs

const p = "s20"; The same picture as frame 01, with the answer where the two promises stood.
const LISTICON = ``; const LENSICON = ``; const icon = (id, x, art) => ${art}; export
default { id: "20", css: `${stageCss("#s20")}${closeCss("#s20")} html(ctx) { return
`${town(ctx, p, { smoke: REACHED, lit: REACHED, reach: REACHED, copies: true, lists: true,
blue Provides a default export as the module's public entry.

[`turborepo-vs-nx/src/scenes/20-trust-or-look.mjs`](https://github.com/quirq-ai/project-films/blob/main/turborepo-vs-nx/src/scenes/20-trust-or-look.mjs) · code · 4641 bytes

### _close.mjs

The last row of every writings film: where to read more, where the essays' source lives, and
who wrote them. The same words, place and look in all of them, so do not restyle it. In the
closing scene (git/src/scenes/21-close.mjs is the pattern): import { closeCss, closeHtml }
from "./_close.mjs"; css: `${closeCss("#s21")} ...` the row sits at y 690, the credit at y
796 html: `.

[`turborepo-vs-nx/src/scenes/_close.mjs`](https://github.com/quirq-ai/project-films/blob/main/turborepo-vs-nx/src/scenes/_close.mjs) · code · 3239 bytes

### _motion.mjs

Motion that the scenes share. The build turns a scene's `motion` into text, so nothing
outside it exists in the page. kit(fn) makes one text of the scene's motion and the helpers
in X. Everything here is a pure function of time: the same second always gives the same
picture. Notable exports: `kit`.

[`turborepo-vs-nx/src/scenes/_motion.mjs`](https://github.com/quirq-ai/project-films/blob/main/turborepo-vs-nx/src/scenes/_motion.mjs) · code · 12682 bytes

### _stage.mjs

The stage every frame from 01 to 20 is played on: the hill town at the left (what is true),
the price tag over the middle (the only judge), and at the right the sheet (what the tool
believes) or the frame's own panel. Places come from town-geo.mjs, so they are the same in
every frame. Colour says one thing each: blue is the change and how far it gets; warm light
is a workshop at work, and the lamp; green is only ever a tool's own "success".

[`turborepo-vs-nx/src/scenes/_stage.mjs`](https://github.com/quirq-ai/project-films/blob/main/turborepo-vs-nx/src/scenes/_stage.mjs) · code · 25324 bytes

_Generated 2026-12-22 13:04 UTC from `main`._
