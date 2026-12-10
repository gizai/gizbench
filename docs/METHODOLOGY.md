# GizBench Methodology (`suite-v1`)

GizBench standardizes local LLM throughput measurements across inference engines so numbers on [bench.gizstack.com](https://bench.gizstack.com) are apples-to-apples, reproducible, and tamper-resistant.

## 1. Versioned Workload Suite (`suite-v1`)

Every CLI run is tagged with `suite_version: "suite-v1"` and uses `temperature = 0` over standard OpenAI `/v1/chat/completions` streaming SSE (with automatic fallback when an engine does not support `stream_options`):

| Workload ID | Concurrency | Prompt Profile | Target Metric |
| --- | ---: | --- | --- |
| `solo-conv` | 1 | Open-ended multi-turn explanation | Single-stream decode (`tok/s`), `TTFT (ms)` |
| `solo-prose` | 1 | High-entropy creative prose (`256`–`512` tok) | Single-stream decode (`tok/s`), `TTFT (ms)` |
| `solo-code` | 1 | Systems code generation (`512` tok) | Single-stream decode (`tok/s`), `TTFT (ms)` |
| `solo-json` | 1 | Strict JSON schema output (`512` tok) | Single-stream decode (`tok/s`), `TTFT (ms)` |
| `parallel-4x` / `8x` / `16x` | 4–16 | Distinct prompts per stream (prevents shared-prefix collapse) | Aggregate decode (`tok/s`), per-stream `tok/s` |
| `parallel-32x-jsonl` / `prose` / `h2h` | 32 | Separated 32× profiles (JSONL, Prose, Head-to-Head) so distinct suites never collide | Aggregate decode (`tok/s`), per-stream `tok/s` |
| `prefill-2k` / `prefill-16k` / `prefill-40k` | 1 | Long-context haystack containing dynamic or canonical needle | Cold prefill (`tok/s`), warm prefix-cache `TTFT (ms)` |

## 2. Dynamic Correctness Gates & 4-Layer Live Attestation

Manual web submission of raw numbers is disabled (`POST /submit` returns `405`). To publish results from `gizbench run --submit` or a local `/monitor` console, the client must authenticate with GitHub and complete a **4-layer live challenge attestation**:

1. **Single-Use Server Challenge (`POST /api/v1/challenge`)**: The server issues an HMAC-signed, time-bounded, single-use nonce bound to a dynamic arithmetic problem (`A * B + C = expected`), a dynamic JSON key challenge, and a dynamic Needle-in-a-Haystack code.
2. **Real Wall-Clock Proof**: Submission must arrive after the actual minimum wall-clock duration required for the reported tokens/throughput (rejects instant replay or synthetic pre-computed JSON).
3. **Dynamic Correctness Gate Verification**: The server independently verifies the model's exact answers to the challenge's dynamic gates (`exact_pass = 1` vs `-1`).
4. **Per-Workload Telemetry Coherence**: Every submitted workload includes streaming `chunk_count`, `decode_ms`, and `wall_ms` checked for internal consistency against reported `decode_tok_s` and `agg_tok_s`, alongside physical sanity ceilings.

## 3. Config Deduplication & Version History

- Each submission computes a deterministic **config slot key** over `(submitter, model, engine, engine_version, os, gpu_vendor, gpu_model, gpu_count, quant, kv_cache, draft_mode, workload_id, slots)`.
- Re-running the same config on the **same `engine_version`** updates the existing row in place rather than stacking duplicate entries.
- Upgrading to a **new `engine_version`** stores a separate row so regressions and speedups across releases stay visible.
- By default, the leaderboard collapses older versions per configuration and displays a compact version badge; checking **"Show older versions"** (`versions=all`) expands the full version history.

## 4. Power Efficiency (`tok/s/W`) & Provenance

- During execution, `cli/probe.giz` samples board power draw via `nvidia-smi` (CUDA) or `rocm-smi` (ROCm/HIP) and computes `tok_per_w = throughput / watts`.
- Official-tool runs (`cli`, `monitor`) link directly to the authenticated submitter's GitHub `@username` and avatar.
- Curated external reports (`curated`) — such as Reddit, GitHub, or vendor benchmarks — require an explicit `source_label` and clickable HTTP(S) `source_url`, added only by moderators via `/moderate` or `POST /api/v1/ingest`.
- Unprivileged runs exceeding `3×` the highest verified run for the same `(model, hardware, workload)` are automatically quarantined as `flagged` until moderated.
