<!-- quirq-wiki-generated repo=book dir=tools -->

# book / tools

Source: [tools](https://github.com/quirq-ai/book/tree/main/tools) in [book](https://github.com/quirq-ai/book).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### agent.mjs

Tiny client for the booking page's agent API. Claude's 10-minute monitor runs it.

[`tools/agent.mjs`](https://github.com/quirq-ai/book/blob/main/tools/agent.mjs) · code · 3754 bytes

### calendar.mjs

Connect your Google Calendar: paste its secret iCal address once. This checks it from your
computer, shows what it read, and saves it to config/calendar-url (ignored by Git, included
in your built image).

[`tools/calendar.mjs`](https://github.com/quirq-ai/book/blob/main/tools/calendar.mjs) · code · 3815 bytes

### setup.mjs

Prepares config/booking.json and the agent token. Coding agents run it with the host's
answers (see AGENTS.md); it can be run again at any time and only changes what you pass.

[`tools/setup.mjs`](https://github.com/quirq-ai/book/blob/main/tools/setup.mjs) · code · 7558 bytes

_Generated 2027-01-01 14:01 UTC from `main`._
