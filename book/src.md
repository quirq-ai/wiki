<!-- quirq-wiki-generated repo=book dir=src -->

# book / src

Source: [src](https://github.com/quirq-ai/book/tree/main/src) in [book](https://github.com/quirq-ai/book).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### booking.js

The booking logic. Claude publishes busy times (and optionally open windows) through the
agent API, peers request slots, and Claude confirms or declines each request after sending
the invite. Notable exports: `BookingError`, `Booking`, `STATUS_TEXT`.

[`src/booking.js`](https://github.com/quirq-ai/book/blob/main/src/booking.js) · code · 11916 bytes

### config.js

Settings come from config/booking.json, and any of them can be overridden by an env
variable. Notable exports: `loadConfig`, `APP_ROOT`.

[`src/config.js`](https://github.com/quirq-ai/book/blob/main/src/config.js) · code · 3195 bytes

### server.js

HTTP server: the public booking page, its JSON API, and the agent API Claude uses to publish
times and answer requests. Notable exports: `createApp`, `main`, `RateLimit`.

[`src/server.js`](https://github.com/quirq-ai/book/blob/main/src/server.js) · code · 10147 bytes

### slots.js

const DAY_NAMES = ['sun', 'mon', 'tue', 'wed', 'thu', 'fri', 'sat'] Notable exports:
`parseHours`, `normalizeBusy`, `windowsFromHours`, `computeSlots`, `slotIsOpen`.

[`src/slots.js`](https://github.com/quirq-ai/book/blob/main/src/slots.js) · code · 4795 bytes

### store.js

Requests and the published availability, each kept in one JSON file written atomically.
Notable exports: `Store`.

[`src/store.js`](https://github.com/quirq-ai/book/blob/main/src/store.js) · code · 1680 bytes

### tz.js

Time zone helpers with no dependencies, built on Intl. Notable exports: `isValidTimeZone`,
`zonedParts`, `offsetMinutes`, `zonedToUtc`.

[`src/tz.js`](https://github.com/quirq-ai/book/blob/main/src/tz.js) · code · 1582 bytes

_Generated 2026-12-06 14:45 UTC from `main`._
