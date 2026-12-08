<!-- quirq-wiki-generated repo=research dir=llm-serving/output/app/llm-benchmark-dashboard/runs/gpt-oss-120b__20261207-230642 -->

# research / llm-serving/output/app/llm-benchmark-dashboard/runs/gpt-oss-120b__20261207-230642

Source: [llm-serving/output/app/llm-benchmark-dashboard/runs/gpt-oss-120b__20261207-230642](https://github.com/quirq-ai/research/tree/main/llm-serving/output/app/llm-benchmark-dashboard/runs/gpt-oss-120b__20261207-230642) in [research](https://github.com/quirq-ai/research).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### context.csv

Csv file `context.csv`. prompt_tokens,model,completed,failed,duration_s,requests_per_s,total
_output_tok_s,per_user_tok_s_p50,per_user_tok_s_p90_slowest,ttft_s_p50,ttft_s_p90,ttft_s_p99
,tpot_ms_p50,tpot_ms_p90,e2e_s_p50,e2e_s_p90,avg_input_tok,avg_output_tok,spec_accept_len,pe
ak_running,peak_waiting,peak_kv_cache_pct,peak_gpu_power_w,prefill_tok_s 1024,gpt-
oss-120b,3,0,4.4,0.69,176.5,183.7,183.7,0.062,0.065,0.065,5.44,5.44,1.45,1.45,1024,256.

[`llm-serving/output/app/llm-benchmark-dashboard/runs/gpt-oss-120b__20261207-230642/context.csv`](https://github.com/quirq-ai/research/blob/main/llm-serving/output/app/llm-benchmark-dashboard/runs/gpt-oss-120b__20261207-230642/context.csv) · code · 803 bytes

### longdocs.csv

Csv file `longdocs.csv`. users,prompt_tokens,model,completed,failed,duration_s,requests_per_
s,total_output_tok_s,per_user_tok_s_p50,per_user_tok_s_p90_slowest,ttft_s_p50,ttft_s_p90,ttf
t_s_p99,tpot_ms_p50,tpot_ms_p90,e2e_s_p50,e2e_s_p90,avg_input_tok,avg_output_tok,spec_accept
_len,peak_running,peak_waiting,peak_kv_cache_pct,peak_gpu_power_w 1,32768,gpt-
oss-120b,4,0,19.9,0.2,102.9,157.8,157.7,1.737,1.745,1.745,6.34,6.34,4.97,4.98,32768,512,0,1.

[`llm-serving/output/app/llm-benchmark-dashboard/runs/gpt-oss-120b__20261207-230642/longdocs.csv`](https://github.com/quirq-ai/research/blob/main/llm-serving/output/app/llm-benchmark-dashboard/runs/gpt-oss-120b__20261207-230642/longdocs.csv) · code · 1070 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `run_id`, `date`, `model`, `hardware`,
`engine`, `settings`, `tests`, `source`, `notes`. Structured data consumed by the
surrounding app or tooling.

[`llm-serving/output/app/llm-benchmark-dashboard/runs/gpt-oss-120b__20261207-230642/meta.json`](https://github.com/quirq-ai/research/blob/main/llm-serving/output/app/llm-benchmark-dashboard/runs/gpt-oss-120b__20261207-230642/meta.json) · code · 1671 bytes

### timeline.csv

Csv file `timeline.csv`. seconds,phase,running,waiting,kv_cache_pct,gpu_util_pct,gpu_power_w
0.0,users c=1,0,0,0.0,0,82.13 1.0,users c=1,0,0,0.0,0,83.08 2.1,users c=1,0,0,0.0,0,84.06
3.1,users c=1,0,0,0.0,0,82.60 4.1,users c=1,0,0,0.0,0,82.36 5.1,users c=1,0,0,0.0,0,82.60
6.2,users c=1,0,0,0.0,0,82.35 7.2,users c=1,0,0,0.0,0,83.08 8.2,users c=1,1,0,0.1,100,181.58
9.3,users c=1,1,0,0.1,100,315.71 10.3,users c=1,1,0,0.2,100,316.80 11.3,users c.

[`llm-serving/output/app/llm-benchmark-dashboard/runs/gpt-oss-120b__20261207-230642/timeline.csv`](https://github.com/quirq-ai/research/blob/main/llm-serving/output/app/llm-benchmark-dashboard/runs/gpt-oss-120b__20261207-230642/timeline.csv) · code · 80420 bytes

### users.csv

Csv file `users.csv`.

[`llm-serving/output/app/llm-benchmark-dashboard/runs/gpt-oss-120b__20261207-230642/users.csv`](https://github.com/quirq-ai/research/blob/main/llm-serving/output/app/llm-benchmark-dashboard/runs/gpt-oss-120b__20261207-230642/users.csv) · code · 1432 bytes

_Generated 2026-12-08 17:18 UTC from `main`._
