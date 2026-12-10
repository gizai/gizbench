# GizBench

**Open-source, cross-engine Local LLM benchmark runner, hardware probe, correctness verifier, and public leaderboard platform** — live at [bench.gizstack.com](https://bench.gizstack.com).

Written end-to-end in [Gizlang](https://github.com/gizai/gizlang) (Apache-2.0) as a single native binary with zero Python dependencies.

## Features

- **Cross-Engine CLI Runner (`gizbench run`)**: Benchmarks any OpenAI-compatible server (`/v1/chat/completions` streaming SSE) — including **GizInfer**, **llama.cpp**, **Basalt**, **vLLM**, **SGLang**, **MLX**, **Ollama**, **TensorRT-LLM**, **ExLlamaV2**, and **Strata** — using the exact same versioned prompts and timing equations (`suite-v1`).
- **Built-In Correctness Gates**: Every CLI run verifies output sanity before claiming speed (exact arithmetic `17 * 23 + 91 = 482`, strict JSON schema validation, and Needle-in-a-Haystack `ALPHA-QUARTZ-88` retrieval).
- **Automatic Hardware & Power Telemetry (`gizbench probe`)**: Detects OS, CPU, RAM, GPU vendor/model/architecture/VRAM/multi-GPU count, and live GPU wattage (`tok/s/W`) and temperature across Linux, macOS, and Windows.
- **Public Leaderboard & Engine Advisor (`gizbench serve`)**:
  - ClickBench / LlamaPerf-style interactive **Runs Table** and **Hardware × Engine Pivot Matrix**
  - **Hardware & Model Advisor** comparing engines side-by-side with pros/cons and copyable launch commands
  - **Open Dataset Export** (`/api/v1/export.jsonl` NDJSON dump of every active public run)
  - **Anti-Abuse & Moderation**: physical sanity bounds, duplicate hash blocking, rate limiting, `3×` outlier auto-flagging, public accuracy flagging, and admin review/takedown
  - **Standard OAuth 2.0 / OIDC (PKCE S256) SSO**: works out of the box with `gizstack.com` OIDC or any standard OIDC provider

## Quick Start

### Build from Source

Requires the open-source [Gizlang](https://github.com/gizai/gizlang) toolchain (`curl -fsSL https://gizstack.com/install | sh` or `npm install -g @gizai/cli`):

```sh
git clone https://github.com/gizai/gizbench.git
cd gizbench
giz build --release main.giz -o gizbench
```

### 1. Probe Local Hardware

```sh
./gizbench probe
./gizbench probe --json
```

### 2. Benchmark Any OpenAI-Compatible Local LLM Server

```sh
# Quick suite (correctness gates + solo conv/prose/code/struct)
./gizbench run --url http://127.0.0.1:8000 --suite quick --md

# Full suite (adds concurrent C=4,8,16,32 + long-context cold/warm prefill) and submit to bench.gizstack.com
./gizbench run --url http://127.0.0.1:8000 \
  --engine llama.cpp --quant Q4_K_M --kv f16 \
  --suite full --out report.json --submit

# Submit a saved report later
./gizbench submit report.json --endpoint https://bench.gizstack.com
```

### 3. Run the Public Leaderboard Server Locally

```sh
./gizbench serve --port 8810 --db bench.db
# Open http://127.0.0.1:8810
```

## REST API & Open Data

All `/api/*` endpoints include `Access-Control-Allow-Origin: *`:

| Method & Route | Description |
| --- | --- |
| `GET /api/v1/export.jsonl` | ClickBench-style NDJSON dump of all active public runs |
| `GET /api/v1/runs` | Filterable, sortable JSON leaderboard runs (`model`, `engine`, `gpu`, `os`, `backend`, `workload`, `verified`, `exact`, `sort`) |
| `POST /api/v1/runs` | Submit a community or CLI run JSON payload |
| `GET /api/v1/meta` | Canonical models, engines, workloads, and aggregate counts |
| `GET /api/v1/advisor?model=qwen4-35b-a3b` | Ranked engine recommendations with relative throughput and launch commands |
| `GET /api/v1/summary` | Compact hardware summary grouped by GPU/engine/model |
| `POST /api/v1/ingest/monitor` | Opt-in 1-click ingestion endpoint for local `/monitor` consoles |
| `POST /api/v1/ingest` | Admin Bearer (`GIZBENCH_INGEST_TOKEN`) verified batch ingestion |
| `POST /api/v1/runs/{id}/flag` | Submit an accuracy or abuse report |
| `POST /api/v1/runs/{id}/moderate` | Admin moderation (`verify`, `unverify`, `flag`, `remove`, `restore`) |

## Repository Layout

```text
gizbench/
├── main.giz               # Unified CLI & server entrypoint (serve, run, submit, probe)
├── workloads/suite_v1.giz # Versioned suite-v1 prompts, distinct pools, and correctness verifiers
├── cli/
│   ├── probe.giz          # Cross-platform OS/CPU/RAM/GPU/power/temperature detector
│   ├── runner.giz         # OpenAI SSE streaming benchmark runner (solo, concurrent, prefill)
│   └── report.giz         # Canonical JSON report encoder/parser, Markdown renderer, HTTP submitter
├── web/
│   ├── schema.giz         # Normalized GizModel @Table definitions (5 tables)
│   ├── seed.giz           # Verified cross-engine seed runs and engine catalog
│   ├── store.giz          # Bootstrap, JSON/NDJSON import, sanity checks, anti-abuse, moderation
│   ├── advisor.giz        # Leaderboard filter/sort, Hardware×Engine matrix, Advisor ranking, JSONL export
│   ├── auth.giz           # Standard OAuth 2.0 / OIDC (PKCE S256) client & signed sessions
│   ├── http.giz           # Web UI routes, REST API, CORS, rate limiting, compressed assets
│   ├── layout.ghtml       # Standalone GizApp page shell (light/dark toggle, OIDC badge)
│   ├── view.ghtml         # SSR views (Leaderboard, Matrix, Advisor, CLI/Data, Submit, Detail, Moderate)
│   └── style.css          # Responsive design system (desktop + mobile, light + dark)
├── tests/                 # Unit, CLI mock-server, and real Chrome CDP browser E2E tests
└── docs/                  # Suite methodology and self-hosting guide
```

## Testing

```sh
giz check main.giz
giz test tests/server.test.giz tests/cli.test.giz
GIZLANG_BROWSER=/usr/bin/google-chrome giz run tests/browser_e2e.giz
```

## License

Apache-2.0 — see [LICENSE](LICENSE).
