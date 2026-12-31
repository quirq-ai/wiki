<!-- quirq-wiki-generated repo=book dir=test -->

# book / test

Source: [test](https://github.com/quirq-ai/book/tree/main/test) in [book](https://github.com/quirq-ai/book).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### calendar.test.js

test('month grid starts on Monday and handles leap years and year boundaries', () => { const
february = monthCells('2028-02'); assert.equal(february[0], null); assert.equal(february[1],
'2028-02-01'); assert.equal(february.filter(Boolean).length, 29);
assert.equal(monthCells('2026-11').length, 42); assert.equal(monthCells('2026-11')[6],
'2026-11-01'); assert Automated test file.

[`test/calendar.test.js`](https://github.com/quirq-ai/book/blob/main/test/calendar.test.js) · code · 2670 bytes

### flow.test.js

const TOKEN = 'agent-token-0123456789abcdefghijkl'; const quiet = { info() {}, error() {} }
Automated test file.

[`test/flow.test.js`](https://github.com/quirq-ai/book/blob/main/test/flow.test.js) · code · 16115 bytes

### ics.test.js

Shaped like Google Calendar's "Secret address in iCal format": CRLF lines, folding,
VTIMEZONE, attendees. Automated test file.

[`test/ics.test.js`](https://github.com/quirq-ai/book/blob/main/test/ics.test.js) · code · 8437 bytes

### setup.test.js

const TOKEN = 'agent-token-0123456789abcdefghijkl'; const quiet = { info() {}, error() {} };
const SVG = '' Automated test file.

[`test/setup.test.js`](https://github.com/quirq-ai/book/blob/main/test/setup.test.js) · code · 7417 bytes

### slots.test.js

test('time zones: Kolkata has no DST, New York does', () => {
assert.equal(zonedToUtc('Asia/Kolkata', 2026, 12, 3, 10, 0).toISOString(),
'2026-12-03T04:30:00.000Z'); assert.equal(offsetMinutes('America/New_York', new
Date('2026-07-01T12:00:00Z')), -240); assert.equal(offsetMinutes('America/New_York', new
Date('2026-12-01T12:00:00Z')), -300); assert.equal(zon Automated test file.

[`test/slots.test.js`](https://github.com/quirq-ai/book/blob/main/test/slots.test.js) · code · 2689 bytes

### sync.test.js

const TOKEN = 'agent-token-0123456789abcdefghijkl'; const SECRET = 'https://calendar.google.
com/calendar/ical/suraj%40quirq.ai/private-0123456789abcdef0123456789abcdef/basic.ics';
const quiet = { info() {}, error() {} } Automated test file.

[`test/sync.test.js`](https://github.com/quirq-ai/book/blob/main/test/sync.test.js) · code · 9300 bytes

_Generated 2026-12-31 13:34 UTC from `main`._
