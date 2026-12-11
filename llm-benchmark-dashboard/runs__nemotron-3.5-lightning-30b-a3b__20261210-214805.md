<!-- quirq-wiki-generated repo=llm-benchmark-dashboard dir=runs/nemotron-3.5-lightning-30b-a3b__20261210-214805 -->

# llm-benchmark-dashboard / runs/nemotron-3.5-lightning-30b-a3b__20261210-214805

Source: [runs/nemotron-3.5-lightning-30b-a3b__20261210-214805](https://github.com/quirq-ai/llm-benchmark-dashboard/tree/main/runs/nemotron-3.5-lightning-30b-a3b__20261210-214805) in [llm-benchmark-dashboard](https://github.com/quirq-ai/llm-benchmark-dashboard).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### context.csv

Csv file `context.csv`. prompt_tokens,model,completed,failed,duration_s,requests_per_s,total
_output_tok_s,per_user_tok_s_p50,per_user_tok_s_p90_slowest,ttft_s_p50,ttft_s_p90,ttft_s_p99
,tpot_ms_p50,tpot_ms_p90,e2e_s_p50,e2e_s_p90,avg_input_tok,avg_output_tok,spec_accept_len,pe
ak_running,peak_waiting,peak_kv_cache_pct,peak_gpu_power_w,prefill_tok_s 1024,nemotron-3.5-
lightning-30b-a3b,3,0,4.5,0.66,169.0,175.8,175.7,0.063,0.065,0.066,5.69,5.69.

[`runs/nemotron-3.5-lightning-30b-a3b__20261210-214805/context.csv`](https://github.com/quirq-ai/llm-benchmark-dashboard/blob/main/runs/nemotron-3.5-lightning-30b-a3b__20261210-214805/context.csv) · code · 1010 bytes

### longdocs.csv

Csv file `longdocs.csv`. users,prompt_tokens,model,completed,failed,duration_s,requests_per_
s,total_output_tok_s,per_user_tok_s_p50,per_user_tok_s_p90_slowest,ttft_s_p50,ttft_s_p90,ttf
t_s_p99,tpot_ms_p50,tpot_ms_p90,e2e_s_p50,e2e_s_p90,avg_input_tok,avg_output_tok,spec_accept
_len,peak_running,peak_waiting,peak_kv_cache_pct,peak_gpu_power_w 1,32768,nemotron-3.5-
lightning-30b-a3b,4,0,15.9,0.25,128.8,172.8,172.7,1.018,1.023,1.024,5.79,5.79,3.98.

[`runs/nemotron-3.5-lightning-30b-a3b__20261210-214805/longdocs.csv`](https://github.com/quirq-ai/llm-benchmark-dashboard/blob/main/runs/nemotron-3.5-lightning-30b-a3b__20261210-214805/longdocs.csv) · code · 1317 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `run_id`, `date`, `model`, `hardware`,
`engine`, `settings`, `tests`, `source`, `notes`. Structured data consumed by the
surrounding app or tooling.

[`runs/nemotron-3.5-lightning-30b-a3b__20261210-214805/meta.json`](https://github.com/quirq-ai/llm-benchmark-dashboard/blob/main/runs/nemotron-3.5-lightning-30b-a3b__20261210-214805/meta.json) · code · 2393 bytes

### timeline.csv

Csv file `timeline.csv`.

[`runs/nemotron-3.5-lightning-30b-a3b__20261210-214805/timeline.csv`](https://github.com/quirq-ai/llm-benchmark-dashboard/blob/main/runs/nemotron-3.5-lightning-30b-a3b__20261210-214805/timeline.csv) · code · 122644 bytes

### users.csv

Csv file `users.csv`. users,model,completed,failed,duration_s,requests_per_s,total_output_to
k_s,per_user_tok_s_p50,per_user_tok_s_p90_slowest,ttft_s_p50,ttft_s_p90,ttft_s_p99,tpot_ms_p
50,tpot_ms_p90,e2e_s_p50,e2e_s_p90,avg_input_tok,avg_output_tok,spec_accept_len,peak_running
,peak_waiting,peak_kv_cache_pct,peak_gpu_power_w 1,nemotron-3.5-lightning-30b-
a3b,24,0,39.6,0.61,170.9,174.6,174.0,0.037,0.058,0.061,5.73,5.75,1.27,3.92,184,282,0,1,0.

[`runs/nemotron-3.5-lightning-30b-a3b__20261210-214805/users.csv`](https://github.com/quirq-ai/llm-benchmark-dashboard/blob/main/runs/nemotron-3.5-lightning-30b-a3b__20261210-214805/users.csv) · code · 1895 bytes

_Generated 2026-12-11 22:32 UTC from `main`._
