<!-- quirq-wiki-generated repo=project-films dir=unit-of-work/lab -->

# project-films / unit-of-work/lab

Source: [unit-of-work/lab](https://github.com/quirq-ai/project-films/tree/main/unit-of-work/lab) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### bills.jsonl

Jsonl file `bills.jsonl`.

[`unit-of-work/lab/bills.jsonl`](https://github.com/quirq-ai/project-films/blob/main/unit-of-work/lab/bills.jsonl) · code · 9769 bytes

### bills.py

Did the jobs an agent finished use more than the jobs it failed? Functions: `tk`, `both`.

[`unit-of-work/lab/bills.py`](https://github.com/quirq-ai/project-films/blob/main/unit-of-work/lab/bills.py) · code · 2284 bytes

### bills.sh

What did finished and failed tries use? One line through bills.py for each public run below,
from the test's own leaderboard (tau2-bench v2.0.0). Streams a few GB and keeps none of it.
for d in bank shop airline; do ./bills.sh "$d"; done > bills.jsonl ./bills.sh bank kimi-k3
(one run only) The bank runs are the ten of 4 Aug 2026 less one, Muse Spark 1.1, whose file
is gone (404 on 16 Dec 2026). The shop and airline r Shebang `#!/usr/bin/env bash`.

[`unit-of-work/lab/bills.sh`](https://github.com/quirq-ai/project-films/blob/main/unit-of-work/lab/bills.sh) · code · 1605 bytes

### bills.txt

Txt file `bills.txt`. Finished or failed: what did the agent use? Made from bills.jsonl
(bills.sh, 16 Dec 2026). Tokens and cost are averages for one try. Cost is the run's own
figure, '-' where it gives none. 'same job' is failed / finished over only the jobs an agent
failed in some tries and finished in others. 'share' is how much of all the tokens a run
used went into tries that failed.

[`unit-of-work/lab/bills.txt`](https://github.com/quirq-ai/project-films/blob/main/unit-of-work/lab/bills.txt) · code · 4182 bytes

### check.sql

Sql file `check.sql`. -- What done means for this job (task 14 of the test's 114 shop jobs),
as three questions for the -- shop's record. Written before any try; nothing here reads the
chat. SELECT (SELECT count(*) FROM items JOIN orders ON id = order_id WHERE item =
'keyboard' AND coming_back AND refund_to = paid_with) AS keyboard_back, (SELECT count(*)
FROM items JOIN orders ON id = order_id WHERE item = 'mouse' AND coming_back AND refu.

[`unit-of-work/lab/check.sql`](https://github.com/quirq-ai/project-films/blob/main/unit-of-work/lab/check.sql) · code · 606 bytes

### job14.sh

How did the agents of 2026 do on the film's job (shop job 14)? One line for each of the
eight shop runs of Feb and March 2026: 1 for each try the test marked finished. Streams the
files, keeps none. ./job14.sh > job14.txt Shebang `#!/usr/bin/env bash`. Fails fast (`set
-e`).

[`unit-of-work/lab/job14.sh`](https://github.com/quirq-ai/project-films/blob/main/unit-of-work/lab/job14.sh) · code · 1088 bytes

### job14.txt

Txt file `job14.txt`. claude-opus-4-5_sierra_2026-02-26: 1 1 1 1 claude-
sonnet-4-5_sierra_2026-02-26: 1 1 1 1 gpt-5-2_sierra_2026-02-26: 1 1 1 1
gpt-5-2-none_sierra_2026-02-26: 1 1 1 1 glm-5-think_sierra_2026-03-02: 1 1 1 1
qwen3.5-397b-a17b-think_sierra_2026-03-02: 1 1 1 1 gemini-3-flash_sierra_2026-03-02: 1 1 1 1
gemini-3-pro_sierra_2026-03-02: 1 1 1 1 32 of 32 tries finished.

[`unit-of-work/lab/job14.txt`](https://github.com/quirq-ai/project-films/blob/main/unit-of-work/lab/job14.txt) · code · 359 bytes

### out.txt

Txt file `out.txt`. === 1. the shop before the job: two orders, five things order_id item
coming_back W5490111 water bottle 0 W5490111 keyboard 0 W5490111 camera 0 W5490111 backpack
0 W7387996 mouse 0.

[`unit-of-work/lab/out.txt`](https://github.com/quirq-ai/project-films/blob/main/unit-of-work/lab/out.txt) · code · 3573 bytes

### replay.jq

Jq file `replay.jq`. The calls of one try that changed the shop, as SQL. The test's own tool
does the same two things: it marks the order "return requested" and lists the items that are
coming back.

[`unit-of-work/lab/replay.jq`](https://github.com/quirq-ai/project-films/blob/main/unit-of-work/lab/replay.jq) · code · 486 bytes

### run.sh

The quirq film's lab. One job from a public test, tried four times by the same AI agent.
Each try is replayed on its own fresh copy of the shop's record: only the calls that the
published run says the agent made. Then the same check, written first, reads each copy. No
model runs here, nothing is sent anywhere, and the answer is the same every time. Shebang
`#!/usr/bin/env bash`. Functions: `sql`, `say`. Fails fast (`set -e`).

[`unit-of-work/lab/run.sh`](https://github.com/quirq-ai/project-films/blob/main/unit-of-work/lab/run.sh) · code · 3449 bytes

### shop.sql

Sql file `shop.sql`. -- One customer's two orders, as the public test stores them
(tau2-bench v2.0.0, retail, db.json). -- The shop, the customer and the orders are made up
by the test. Names and addresses are left out. CREATE TABLE orders (id TEXT PRIMARY KEY,
paid_with TEXT, status TEXT, refund_to TEXT); CREATE TABLE items (order_id TEXT, item TEXT,
price REAL, coming_back INTEGER DEFAULT 0); INSERT INTO orders VALUES ('W5490111', 'cre.

[`unit-of-work/lab/shop.sql`](https://github.com/quirq-ai/project-films/blob/main/unit-of-work/lab/shop.sql) · code · 775 bytes

### table.py

Makes bills.txt from bills.jsonl: what finished and failed tries used, run by run.

[`unit-of-work/lab/table.py`](https://github.com/quirq-ai/project-films/blob/main/unit-of-work/lab/table.py) · code · 2650 bytes

### tries.json

JSON document `tries.json` whose top-level keys are `agent`, `customer_played_by`, `day`,
`tries`. Structured data consumed by the surrounding app or tooling.

[`unit-of-work/lab/tries.json`](https://github.com/quirq-ai/project-films/blob/main/unit-of-work/lab/tries.json) · code · 3666 bytes

### tries.py

Reads one published results file of the test from stdin and writes the four recorded tries
at task 14 to stdout: what each one changed in the shop, its last words, and what it used.
Functions: `words`.

[`unit-of-work/lab/tries.py`](https://github.com/quirq-ai/project-films/blob/main/unit-of-work/lab/tries.py) · code · 2980 bytes

_Generated 2026-12-25 12:45 UTC from `main`._
