<!-- quirq-wiki-generated repo=book dir=public -->

# book / public

Source: [public](https://github.com/quirq-ai/book/tree/main/public) in [book](https://github.com/quirq-ai/book).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### app.css

Stylesheet `app.css` for layout and visual treatment in this folder. Leading class selectors
include `booking-card`, `meeting-details`, `avatar`, `host-name`, `description`, `meeting-
meta`, `meta-row`, `icon`, and 59 more. Defines or consumes CSS custom properties (design
tokens).

[`public/app.css`](https://github.com/quirq-ai/book/blob/main/public/app.css) · code · 17082 bytes

### app.js

const $ = (id) => document.getElementById(id); const params = new
URLSearchParams(location.search); let cfg, code = params.get('code') || '', duration, slots
= [], grouped = new Map(); let chosen = null, day = validDateKey(params.get('date')) ?
params.get('date') : null; let viewMonth, paused = true, loading = false, loadError = '',
step = 'pick', requestNum.

[`public/app.js`](https://github.com/quirq-ai/book/blob/main/public/app.js) · code · 19161 bytes

### calendar.js

export function dateKey(value, timeZone) { const parts = new Intl.DateTimeFormat('en-US', {
timeZone, year: 'numeric', month: '2-digit', day: '2-digit' }).formatToParts(new
Date(value)); const part = (name) => parts.find((p) => p.type === name).value; return
${part('year')}-${part('month')}-${part('day')}; } Notable exports: `dateKey`,
`validDateKey`, `shiftMonth`, `shiftDate`, `startOfWeek`, `weekDates`, `weekRows`

[`public/calendar.js`](https://github.com/quirq-ai/book/blob/main/public/calendar.js) · code · 2892 bytes

### favicon.svg

SVG graphic `favicon.svg` (7.9 KB). Vector artwork used by the UI, docs, or brand; not
executable source.

[`public/favicon.svg`](https://github.com/quirq-ai/book/blob/main/public/favicon.svg) · code · 8056 bytes

### index.html

HTML document `index.html` titled “Book a meeting”. Book a meeting.

[`public/index.html`](https://github.com/quirq-ai/book/blob/main/public/index.html) · code · 10201 bytes

### quirq-logo.svg

SVG graphic `quirq-logo.svg` (1.8 KB). Vector artwork used by the UI, docs, or brand; not
executable source.

[`public/quirq-logo.svg`](https://github.com/quirq-ai/book/blob/main/public/quirq-logo.svg) · code · 1886 bytes

### status.html

HTML document `status.html` titled “Your booking request”. Your booking request.

[`public/status.html`](https://github.com/quirq-ai/book/blob/main/public/status.html) · code · 1270 bytes

### status.js

const $ = (id) => document.getElementById(id); const id =
location.pathname.split('/').pop(); const token = location.hash.slice(1); const tz =
Intl.DateTimeFormat().resolvedOptions().timeZone || 'UTC'; let pending = false.

[`public/status.js`](https://github.com/quirq-ai/book/blob/main/public/status.js) · code · 2726 bytes

_Generated 2026-12-03 05:45 UTC from `main`._
