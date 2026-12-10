# GizBench Methodology (`suite-v1`)

GizBench standardizes local LLM throughput measurements across inference engines so numbers on [bench.gizstack.com](https://bench.gizstack.com) are apples-to-apples and reproducible.

## 1. Versioned Workload Suite (`suite-v1`)

Every CLI run is tagged with `suite_version: "suite-v1"` and uses `temperature = 0` over standard OpenAI `/v1/chat/completions` streaming SSE:

| Workload ID | Concurrency | Prompt Profile | Target Metric |
| --- | ---: | --- | --- |
| `solo-conv` | 1 | Open-ended multi-turn explanation | Single-stream decode (`tok/s`), `TTFT (ms)` |
| `solo-prose` | 1 | High-entropy creative prose (`256`–`512` tok) | Single-stream decode (`tok/s`), `TTFT (ms)` |
| `solo-code` | 1 | Systems code generation (`512` tok) | Single-stream decode (`tok/s`), `TTFT (ms)` |
| `solo-json` | 1 | Strict JSON schema output (`512` tok) | Single-stream decode (`tok/s`), `TTFT (ms)` |
| `parallel-4x` / `8x` / `16x` / `32x` | 4–32 | Distinct prompts per stream (prevents artificial shared-prefix collapse) | Aggregate decode (`tok/s`), per-stream `tok/s` |
| `prefill-2k` / `prefill-16k` / `prefill-40k` | 1 | Long-context haystack containing needle `ALPHA-QUARTZ-88` | Cold prefill (`tok/s`), warm prefix-cache `TTFT (ms)` |

## 2. Correctness Gates (`exact_pass`)

Fast gibberish is worse than slow text. Before recording throughput, `gizbench run` executes built-in correctness checks (`workloads/suite_v1.giz`):

1. **Exact Arithmetic**: `17 * 23 + 91` must yield `482`.
2. **Structured JSON Validity**: Prompted JSON object must parse cleanly and contain every required field.
3. **Needle-in-a-Haystack (Full Suite)**: Long-context prompt must accurately retrieve `ALPHA-QUARTZ-88`.

Runs that pass all executed gates record `exact_pass = 1` (`Exact Pass`); failures record `exact_pass = -1` and are visibly flagged on the leaderboard.

## 3. Power Efficiency (`tok/s/W`)

During execution, `cli/probe.giz` samples board power draw via `nvidia-smi` (CUDA) or `rocm-smi` (ROCm/HIP) and computes `tok_per_w = throughput / watts`, stored as fixed-point tenths (`tok_per_w_x10`) for exact SQL sorting.

## 4. Provenance, Anti-Abuse & Moderation

Every run carries a `source_kind` (`internal`, `curated`, `cli`, `monitor`, `community`) and a moderation `status` (`verified`, `unverified`, `flagged`, `removed`):

1. **Physical Sanity Validation**: Rejects negative/NaN values, `gpu_count` outside `1..16`, `slots` outside `1..1024`, solo decode `> 25,000 tok/s`, aggregate decode `> 500,000 tok/s`, prefill `> 2,000,000 tok/s`, inconsistent `agg > slots * solo * 1.25`, or non-HTTP(S) provenance URLs.
2. **Deduplication & Rate Limiting**: Identical payloads match `dedup_hash`; write endpoints enforce per-client and global token buckets.
3. **Automatic Outlier Quarantine**: Unprivileged submissions exceeding `3×` the highest verified run for the same `(model, hardware, workload)` (or `> 5,000 tok/s` solo decode on non-tiny models) are automatically saved as `flagged` until reviewed.
4. **Community Flagging & Takedown**: Visitors can flag suspicious or inaccurate runs; 2+ distinct flags automatically move an `unverified` run to `flagged`. Admins review queues at `/moderate` and may `verify`, `unverify`, `flag`, `remove` (soft-delete audit), or `restore` runs.
