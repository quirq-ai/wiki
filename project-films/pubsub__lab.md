<!-- quirq-wiki-generated repo=project-films dir=pubsub/lab -->

# project-films / pubsub/lab

Source: [pubsub/lab](https://github.com/quirq-ai/project-films/tree/main/pubsub/lab) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### listener.pl

Pl file `listener.pl`. A listener that speaks the Postgres wire protocol and counts what it
is told. listener.pl NAME STATUS_FILE prints nothing; writes "count last gaps kettles" to
STATUS_FILE Each announcement starts with the sale number: "sale 5000 kettle ...". Pause it
with STOP.

[`pubsub/lab/listener.pl`](https://github.com/quirq-ai/project-films/blob/main/pubsub/lab/listener.pl) · code · 1627 bytes

### log.sh

Runs inside the same offline Redis container, after redis.sh. The same 50,000 sales, but
written to a log (Redis Streams) and read by three groups, each with its own place in it.
Shebang `#!/bin/sh`. Functions: `read_all`, `one`. Fails fast (`set -e`).

[`pubsub/lab/log.sh`](https://github.com/quirq-ai/project-films/blob/main/pubsub/lab/log.sh) · code · 1906 bytes

### out.txt

Txt file `out.txt`. == the server redis v=7.4.11 default limit for a listener: pubsub
33554432 8388608 60.

[`pubsub/lab/out.txt`](https://github.com/quirq-ai/project-films/blob/main/pubsub/lab/out.txt) · code · 3870 bytes

### postgres.sh

Runs inside the offline Postgres container, all settings at their defaults. A trigger
announces every saved sale; the listener that writes the report stops reading; the shop
keeps selling until Postgres refuses. Announcements are 7,900 bytes, close to the most
Postgres allows (7,999), so that the queue can be filled in minutes and not in days. Shebang
`#!/bin/bash`. Functions: `q`, `say`, `add`. Fails fast (`set -e`).

[`pubsub/lab/postgres.sh`](https://github.com/quirq-ai/project-films/blob/main/pubsub/lab/postgres.sh) · code · 4494 bytes

### redis.sh

Runs inside the offline Redis container, with Redis's default limits. Three listeners ask
for "sales"; the one that writes the report stops reading; the shop announces 50,000 sales
of 1,000 bytes each. Shebang `#!/bin/sh`. Functions: `count`, `last`. Fails fast (`set -e`).

[`pubsub/lab/redis.sh`](https://github.com/quirq-ai/project-films/blob/main/pubsub/lab/redis.sh) · code · 3354 bytes

### run.sh

The slow listener, for real: the same shop and the same three listeners, in Redis, then in a
log (Redis Streams), then in Postgres, all with their default limits. Shebang `#!/bin/bash`.
Functions: `clean`. Fails fast (`set -e`).

[`pubsub/lab/run.sh`](https://github.com/quirq-ai/project-films/blob/main/pubsub/lab/run.sh) · code · 2060 bytes

_Generated 2026-12-16 01:40 UTC from `main`._
