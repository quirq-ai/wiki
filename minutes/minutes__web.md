<!-- quirq-wiki-generated repo=minutes dir=minutes/web -->

# minutes / minutes/web

Source: [minutes/web](https://github.com/quirq-ai/minutes/tree/main/minutes/web) in [minutes](https://github.com/quirq-ai/minutes).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### app.js

const $ = s => document.querySelector(s); function h(tag, props = {}, ...kids) { const el =
document.createElement(tag); for (const [k, v] of Object.entries(props)) { if (v == null ||
v === false) continue; if (k.startsWith('on')) el.addEventListener(k.slice(2), v); else if
(k in el && typeof v !== 'string') el[k] = v; else el.setAttribute(k, v === true ? ''.

[`minutes/web/app.js`](https://github.com/quirq-ai/minutes/blob/main/minutes/web/app.js) · code · 38969 bytes

### geist-license.txt

Txt file `geist-license.txt`. Copyright (c) 2023 Vercel, in collaboration with
basement.studio.

[`minutes/web/geist-license.txt`](https://github.com/quirq-ai/minutes/blob/main/minutes/web/geist-license.txt) · code · 4368 bytes

### geist.woff2

Binary WOFF2 asset (55.5 KB). Left unsummarized; open the file in the source repository if
you need the actual bytes. Wiki pages do not copy images, fonts, archives, or other
generated blobs.

[`minutes/web/geist.woff2`](https://github.com/quirq-ai/minutes/blob/main/minutes/web/geist.woff2) · binary · 56800 bytes

### icon.svg

SVG graphic `icon.svg` (328 bytes). Vector artwork used by the UI, docs, or brand; not
executable source.

[`minutes/web/icon.svg`](https://github.com/quirq-ai/minutes/blob/main/minutes/web/icon.svg) · code · 328 bytes

### index.html

HTML document `index.html` titled “Minutes · quirq”. Minutes · quirq.

[`minutes/web/index.html`](https://github.com/quirq-ai/minutes/blob/main/minutes/web/index.html) · code · 3780 bytes

### login.html

HTML document `login.html` titled “Sign in to Minutes · quirq”. Sign in to Minutes · quirq.

[`minutes/web/login.html`](https://github.com/quirq-ai/minutes/blob/main/minutes/web/login.html) · code · 612 bytes

### login.js

Signing in on a server. Clerk shows the form and knows the person; Minutes then starts its
own session.

[`minutes/web/login.js`](https://github.com/quirq-ai/minutes/blob/main/minutes/web/login.js) · code · 2940 bytes

### manifest.webmanifest

Webmanifest file `manifest.webmanifest`. { "name": "Minutes by quirq", "short_name":
"Minutes", "start_url": "/", "display": "standalone", "background_color": "#09090b",
"theme_color": "#09090b", "icons": [{ "src": "/icon.svg", "sizes": "any", "type":
"image/svg+xml" }] }.

[`minutes/web/manifest.webmanifest`](https://github.com/quirq-ai/minutes/blob/main/minutes/web/manifest.webmanifest) · code · 246 bytes

### quirq.svg

SVG graphic `quirq.svg` (1.8 KB). Vector artwork used by the UI, docs, or brand; not
executable source.

[`minutes/web/quirq.svg`](https://github.com/quirq-ai/minutes/blob/main/minutes/web/quirq.svg) · code · 1875 bytes

### recorder.js

Captures sound and picture in the browser and streams them to disk once a second. Notable
exports: `api`, `Recorder`, `QUALITY`, `hosted`, `isMac`, `canHearComputer`, `sleep`.

[`minutes/web/recorder.js`](https://github.com/quirq-ai/minutes/blob/main/minutes/web/recorder.js) · code · 18425 bytes

### style.css

quirq's colours and type: warm ink on near-black, Geist. The font is served from here, never
from elsewhere. Leading class selectors include `icon`, `alert`, `hint`, `rail`, `brand`,
`modes`, `mode`, `guide`, and 32 more. Defines or consumes CSS custom properties (design
tokens).

[`minutes/web/style.css`](https://github.com/quirq-ai/minutes/blob/main/minutes/web/style.css) · code · 15342 bytes

_Generated 2026-12-25 12:44 UTC from `main`._
