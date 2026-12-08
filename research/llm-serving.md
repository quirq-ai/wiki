<!-- quirq-wiki-generated repo=research dir=llm-serving -->

# research / llm-serving

Source: [llm-serving](https://github.com/quirq-ai/research/tree/main/llm-serving) in [research](https://github.com/quirq-ai/research).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### AGENTS.md

The agent/workspace instructions (“Agent instructions: llm-serving”). Read the root
[AGENTS.md](../AGENTS.md) first. This file adds instructions for this topic only.

[`llm-serving/AGENTS.md`](https://github.com/quirq-ai/research/blob/main/llm-serving/AGENTS.md) · code · 1704 bytes

### GOAL.md

Markdown page “Goal: llm-serving”. quirq runs open-weight LLMs on its own GPU machine.
Before anyone builds on that API, they need to know what it can carry: how fast one person
gets an answer, how many people can use it at once, what happens past that, and how long
prompts change the wait. This topic answers that for one machine and one model, and two
models compared, with every number traceable to a raw benchmark result.

[`llm-serving/GOAL.md`](https://github.com/quirq-ai/research/blob/main/llm-serving/GOAL.md) · code · 3130 bytes

### README.md

The project README (“LLM serving”). How fast, and for how many people at once, one RTX PRO
6000 serves eight open-weight models with vLLM: speed per user, total throughput, time to
first token, prompt length, and where each model's capacity limit comes from; and how well
each answers, on a 2,000-question MMLU-Pro sample. Two large models (Qwen4-35B-A3B, gpt-
oss-120b) and six smaller ones picked for voice and chat assistants.

[`llm-serving/README.md`](https://github.com/quirq-ai/research/blob/main/llm-serving/README.md) · code · 20299 bytes

### package.json

npm package manifest for `llm-serving`. Scripts: `build`, `dev`.

[`llm-serving/package.json`](https://github.com/quirq-ai/research/blob/main/llm-serving/package.json) · code · 215 bytes

_Generated 2026-12-08 17:18 UTC from `main`._
