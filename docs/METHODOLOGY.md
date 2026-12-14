# GizBench Methodology (`suite-v1`)

GizBench standardizes local LLM throughput measurements across inference engines so numbers on [bench.gizstack.com](https://bench.gizstack.com) are apples-to-apples, reproducible, and verified for telemetry coherence.

## 1. Versioned Workload Suite (`suite-v1`)

Every CLI run is tagged with `suite_version: "suite-v1"` and uses `temperature = 0` over standard OpenAI `/v1/chat/completions` streaming SSE (with automatic fallback when an engine does not support `stream_options`):

| Workload ID | Concurrency | Prompt Profile | Target Metric |
| --- | ---: | --- | --- |
| `solo-conv` | 1 | Open-ended multi-turn explanation | Single-stream decode (`tok/s`), `TTFT (ms)` |
| `solo-prose` | 1 | High-entropy creative prose (`256`–`512` tok) | Single-stream decode (`tok/s`), `TTFT (ms)` |
| `solo-code` | 1 | Systems code generation (`512` tok) | Single-stream decode (`tok/s`), `TTFT (ms)` |
| `solo-json` | 1 | Strict JSON schema output (`512` tok) | Single-stream decode (`tok/s`), `TTFT (ms)` |
| `parallel-4x` / `8x` / `16x` | 4–16 | Distinct prompts per stream (prevents shared-prefix collapse) | Aggregate decode (`tok/s`), per-stream `tok/s`, TTFT p50/p95/max |
| `parallel-32x-jsonl` / `prose` / `h2h` | 32 | Separated 32× profiles (JSONL, Prose, Head-to-Head) so distinct suites never collide | Aggregate decode (`tok/s`), per-stream `tok/s` |
| `parallel-64x` / `128x` / `256x` / `Nx` (`--suite swarm`) | 2–1,024 | 3-axis polyglot coding pool (16 languages × 16 systems modules × 4 variants = 1,024 unique prompts), auto-scaling to server slots or `--concs` | Sustained avg & live peak `tok/s`, active GPU lanes, exact token sum, TTFT p50/p95/max |
| `prefill-2k` / `prefill-16k` / `prefill-40k` | 1 | Long-context haystack containing dynamic or canonical needle | Cold prefill (`tok/s`), warm prefix-cache `TTFT (ms)` |

A first-party Lab row states its method in `suite_version`, and every run in GizBench carries an explicit **comparability track** (`track`) and **condition disclosures** (`conditions`):

- **`suite` (Standardized `suite-v1`)**: measured via this CLI or `/monitor` over the engine's HTTP OpenAI SSE endpoint with public prompts, dynamic correctness gates, and live telemetry.
- **`serving` (HTTP Serving)**: full HTTP serving benchmark on an unmodified core engine with standard serving capabilities and reproducible public methodology.
- **`kernel` (In-Process Bench)**: engine-native CLI microbenchmark (`llm-bench`, `llama-bench`, `basalt-bench`, `rustingstrata bench`, `trtllm-bench`, `mlx_lm.generate`) executed inside the engine process without an HTTP/SSE server.
- **`custom` (Specialized / Patched)**: runtime overlay (such as FlashSpec over vLLM), non-upstream source/kernel patch, stripped-modality profile (`--language-model-only` / `--no-vision`), disabled prefix caching, short-context cap (`<=16K` on a long-context model), or unpublished benchmark prompt set.

### Engine Lineage & Matrix Fairness

- **Engine taxonomy (`core` / `overlay` / `fork`)**: runtime overlays (`FlashSpec` on `vLLM`) and downstream forks (`Strata`, `PolyStrata` on `llama.cpp`) are tracked as separate engines with clickable parent lineage so they never overwrite or misrepresent their upstream core engine's results.
- **Structured condition tags**: objective disclosures (`overlay`, `custom-patch`, `in-process`, `text-only`, `no-prefix-cache`, `short-ctx`, `private-suite`, `ext-drafter`, `fp8-kv-uncal`, `low-bit-kv`, `ram-offload`) are derived symmetrically from launch flags and curated metadata across every engine — including first-party GizStack runs.
- **Matrix `Best` rule**: by default (`Best: Standard`), green `Best` ranks unmodified engines across HTTP Serving (`suite`, `serving`) and engine-native CLI benches (`kernel`, transparently tagged `In-Process`, with HTTP serving preferred when the same engine has both on a GPU), while `Specialized` (`custom`) overlays and custom patches stay disclosed separately. Switching to **All (No Exclusions)** (`?best=all`) removes every exclusion so raw peaks across all tracks compete for `Best`.
- **Pareto Frontier (`?view=pareto`)**: plots interactivity (per-user tok/s) against system throughput (aggregate tok/s) with a dashed Pareto Frontier curve over unmodified engines by default, or across all runs under `?best=all`.
- **Engine Advisor (`/advisor`)**: defaults to unmodified engines (`track=standard` = `suite` + `serving` + `kernel`), with 1-click selectors for `HTTP Serving Only` (`track=comparable`), `suite-v1 Only` (`track=suite`), and `All (No Exclusions)` (`track=all`).

## 2. Dynamic Correctness Gates & 4-Layer Live Challenge Checks

Manual web submission of raw numbers is disabled (`POST /submit` returns `405`). To publish results from `gizbench run --submit` or a local `/monitor` console, the client must authenticate with GitHub and pass **4 automated live challenge checks**:

1. **Single-Use Server Challenge (`POST /api/v1/challenge`)**: The server issues an HMAC-signed, time-bounded, single-use nonce bound to a dynamic arithmetic problem (`A * B + C = expected`), a dynamic JSON key challenge, and a dynamic Needle-in-a-Haystack code.
2. **Real Wall-Clock Elapsed Check**: Submission must arrive after the actual minimum wall-clock duration required for the reported tokens/throughput (rejects instant replay or synthetic pre-computed JSON).
3. **Dynamic Correctness Gate Verification**: The server independently verifies the model's exact answers to all 3 dynamic gates (`arithmetic`, `json`, and `niah`) before awarding `exact_pass = 1` (for both CLI and `/monitor` submissions).
4. **Per-Workload Telemetry Coherence**: Every submitted workload includes streaming `chunk_count`, `decode_ms`, and `wall_ms` checked for internal consistency against reported `decode_tok_s` and `agg_tok_s`, alongside physical sanity ceilings.

> **Threat model note:** Because a local submitter controls their own machine and network, these challenge checks deter casual scripting, replay, and inconsistent telemetry rather than acting as hardware DRM. High-outlier submissions (`> 3×` the top verified row for the same `(model, hardware, workload)`) are automatically quarantined as `flagged` until a moderator reviews them.

## 3. Config Deduplication & Version History

- Each submission computes a deterministic **config slot key** over `(submitter, model, engine, engine_version, os, gpu_vendor, gpu_model, gpu_count, quant, kv_cache, draft_mode, workload_id, slots)`.
- Re-running the same config on the **same `engine_version`** updates the existing row in place rather than stacking duplicate entries.
- Upgrading to a **new `engine_version`** stores a separate row so regressions and speedups across releases stay visible.
- By default, the leaderboard collapses older versions per configuration and displays a compact version badge; checking **"Show older versions"** (`versions=all`) expands the full version history.

## 4. Power Efficiency (`tok/s/W`), Live Telemetry & Provenance

- During execution, `cli/runner.giz` continuously polls `/monitor/data` (when exposed by the target server) and `cli/probe.giz` (`nvidia-smi` / `rocm-smi`) every 200 ms to capture sustained board power (`watts`), `tok_per_w = throughput / watts`, peak VRAM (`vram_used_mib`), peak active GPU lanes (`active_slots_peak`), and live peak decode rate (`peak_agg_tps`).
- Passing `--ui`, `--record out.mp4`, or `--thumb out.png` streams the exact same runner telemetry through `cli/studio.giz` to render an adaptive live grid, wall-clock 1.0× H.264 1080p MP4 recording, and 1280×720 thumbnail with zero duplicate measurement paths.
- Official-tool runs (`cli`, `monitor`) link directly to the authenticated submitter's GitHub `@username` and avatar.
- Curated external reports (`curated`) — such as Reddit, GitHub, or vendor benchmarks — require an explicit `source_label` and clickable HTTP(S) `source_url`, added only by moderators via `/moderate` or `POST /api/v1/ingest`.
- Unprivileged runs exceeding `3×` the highest verified run for the same `(model, hardware, workload)` are automatically quarantined as `flagged` until moderated.
