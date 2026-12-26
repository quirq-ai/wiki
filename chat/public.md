<!-- quirq-wiki-generated repo=chat dir=public -->

# chat / public

Source: [public](https://github.com/quirq-ai/chat/tree/main/public) in [chat](https://github.com/quirq-ai/chat).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### apple-touch-icon.png

Binary PNG asset (2.8 KB). Left unsummarized; open the file in the source repository if you
need the actual bytes. Wiki pages do not copy images, fonts, archives, or other generated
blobs.

[`public/apple-touch-icon.png`](https://github.com/quirq-ai/chat/blob/main/public/apple-touch-icon.png) · binary · 2832 bytes

### favicon.svg

SVG graphic `favicon.svg` (328 bytes). Vector artwork used by the UI, docs, or brand; not
executable source.

[`public/favicon.svg`](https://github.com/quirq-ai/chat/blob/main/public/favicon.svg) · code · 328 bytes

### offline.html

HTML document `offline.html` titled “quirq chat · offline”. quirq chat · offline.

[`public/offline.html`](https://github.com/quirq-ai/chat/blob/main/public/offline.html) · code · 1608 bytes

### sw.js

quirq chat's service worker. It lets the app be installed and shows a page of its own when
there is no connection. It keeps nothing of anyone's chats: pages and API answers always
come from the network, and the one thing stored is the offline page (public/offline.html,
which needs nothing else to show).

[`public/sw.js`](https://github.com/quirq-ai/chat/blob/main/public/sw.js) · code · 1325 bytes

### voice-worklet.js

Voice mode: turns the microphone into 16 kHz 16-bit mono PCM in 20 ms chunks for the
realtime API. Each output sample is the mean of the input samples it covers (a box filter
against aliasing).

[`public/voice-worklet.js`](https://github.com/quirq-ai/chat/blob/main/public/voice-worklet.js) · code · 1122 bytes

_Generated 2026-12-26 12:00 UTC from `main`._
