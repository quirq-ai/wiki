<!-- quirq-wiki-generated repo=chat dir=e2e -->

# chat / e2e

Source: [e2e](https://github.com/quirq-ai/chat/tree/main/e2e) in [chat](https://github.com/quirq-ai/chat).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### attach.mjs

End-to-end check of photos and clips in the chat, against the real Clerk instance and
gateway (Qwen4).

[`e2e/attach.mjs`](https://github.com/quirq-ai/chat/blob/main/e2e/attach.mjs) · code · 17784 bytes

### connectors.mjs

End-to-end check of connectors (MCP servers), against the real Clerk instance and inference
gateway.

[`e2e/connectors.mjs`](https://github.com/quirq-ai/chat/blob/main/e2e/connectors.mjs) · code · 21421 bytes

### developers.mjs

End-to-end check of the Developers page against the real Clerk instance and an inference
gateway. Makes a throwaway user, signs in, and goes through every tab: makes keys (one
limited to a model, one expiring), calls the gateway with them, reads usage and requests,
the quickstart, tools, models, the playground, and asks for Pro, which it approves through
the admin API as chat-admin would. Then a team: a throwaway organization with a key.

[`e2e/developers.mjs`](https://github.com/quirq-ai/chat/blob/main/e2e/developers.mjs) · code · 15985 bytes

### disk-full.mjs

End-to-end check that a full disk stops photos and clips but not the chat. Start the app
with MIN_FREE_BYTES larger than its disk (e.g. MIN_FREE_BYTES=1e15), then: node --env-
file=.env.local e2e/disk-full.mjs <app url> <media dir> media dir: dog.png (e2e/make-
media.sh makes it). Makes a throwaway Clerk user and deletes it.

[`e2e/disk-full.mjs`](https://github.com/quirq-ai/chat/blob/main/e2e/disk-full.mjs) · code · 3897 bytes

### flow.mjs

End-to-end check against the real Clerk instance and the real inference gateway. Makes a
throwaway user, signs in as it, chats, and checks keys, usage, history, rename, delete, stop
and tool calls; then revokes the user's keys and deletes the user. Run: node --env-
file=.env.local e2e/flow.mjs <app url> <screenshot dir>.

[`e2e/flow.mjs`](https://github.com/quirq-ai/chat/blob/main/e2e/flow.mjs) · code · 14765 bytes

### make-media.sh

Makes the files e2e/attach.mjs sends. Needs ffmpeg and python3. Usage: e2e/make-media.sh
speech.wav: someone (or text to speech) saying "What number is written on the card I'm
holding up?" Shebang `#!/bin/sh`. Functions: `q`. Fails fast (`set -e`).

[`e2e/make-media.sh`](https://github.com/quirq-ai/chat/blob/main/e2e/make-media.sh) · code · 2736 bytes

### mcp-servers.mjs

Small MCP servers for the connectors end-to-end test, all on 127.0.0.1 (run the app with
MCP_UNSAFE_ALLOW_ORIGINS set to them, or it refuses them as not on the public internet):
:9101/mcp "Notes": needs a sign-in (OAuth; its authorization server on :9102 lets anyone
in). list_notes and secret_word only read; add_note changes something, so the app asks
first. :9103/mcp "Keyed": needs the header X-Api-Key: test-key-123.

[`e2e/mcp-servers.mjs`](https://github.com/quirq-ai/chat/blob/main/e2e/mcp-servers.mjs) · code · 6012 bytes

### perf.mjs

Timings of answers on a running app, split into the model's turns and the tools' time: a
plain answer, the calculator, web searches and reading a page. Makes a throwaway Clerk user
like flow.mjs, deletes its chats, keys and the user at the end. Run: node --env-
file=.env.local e2e/perf.mjs <app url> [rounds of searches].

[`e2e/perf.mjs`](https://github.com/quirq-ai/chat/blob/main/e2e/perf.mjs) · code · 5957 bytes

### pwa.mjs

Checks that quirq chat installs as an app (PWA) and that its service worker keeps nothing
private. Uses a production build (the service worker registers only there). Makes a
throwaway user, revokes its keys and deletes it at the end. Run: node --env-file=.env.local
e2e/pwa.mjs <app url> <screenshot dir>.

[`e2e/pwa.mjs`](https://github.com/quirq-ai/chat/blob/main/e2e/pwa.mjs) · code · 11352 bytes

### video.mjs

End-to-end check of video in voice mode: Chromium plays an MJPEG file as its camera (an
orange card with "42" on it) and a WAV file as its microphone (two spoken questions about
it), against the real Clerk instance and a gateway with pictures in /v1/realtime.

[`e2e/video.mjs`](https://github.com/quirq-ai/chat/blob/main/e2e/video.mjs) · code · 12499 bytes

### voice.mjs

End-to-end check of voice mode with a real microphone stream: Chromium plays a WAV file as
its microphone (two spoken questions with pauses), against the real Clerk instance and the
real gateway (speech to text, Qwen4, text to speech). Checks that both questions are heard
and answered out loud, that the exchanges are saved in a new chat (and still there after a
reload), and that ending voice mode releases the microphone.

[`e2e/voice.mjs`](https://github.com/quirq-ai/chat/blob/main/e2e/voice.mjs) · code · 7252 bytes

_Generated 2027-01-02 12:42 UTC from `main`._
