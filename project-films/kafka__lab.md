<!-- quirq-wiki-generated repo=project-films dir=kafka/lab -->

# project-films / kafka/lab

Source: [kafka/lab](https://github.com/quirq-ai/project-films/tree/main/kafka/lab) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### out.txt

Txt file `out.txt`. date: 2026-12-16 machine: Darwin arm64, Apple M4 Max, Python 3.12.7 ==
1. the request, rebuilt from its fields captured 139 bytes, rebuilt 139 bytes, identical:
True the batch inside it: 78 bytes, of which the message is 10.

[`kafka/lab/out.txt`](https://github.com/quirq-ai/project-films/blob/main/kafka/lab/out.txt) · code · 904 bytes

### run.sh

Run: sh lab/run.sh > lab/out.txt (from kafka/). Not a Kafka broker: see wire.py. Shebang
`#!/bin/sh`. Fails fast (`set -e`).

[`kafka/lab/run.sh`](https://github.com/quirq-ai/project-films/blob/main/kafka/lab/run.sh) · code · 402 bytes

### wire.py

Checks the article's captured Kafka bytes without Kafka, and times a write against a flush.
Runnable as a script via `if __name__ == '__main__'`. Functions: `crc32c`, `uvarint`,
`varint`, `compact`, `batch`, `request`, `check`, `part_bytes`, and 3 more.

[`kafka/lab/wire.py`](https://github.com/quirq-ai/project-films/blob/main/kafka/lab/wire.py) · code · 5742 bytes

_Generated 2026-12-20 11:20 UTC from `main`._
