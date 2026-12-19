<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/vokbench-logo-dark.svg">
  <img src="docs/images/vokbench-logo-light.svg" alt="VokBench" width="320">
</picture>

# VokBench

**VokBench is an open-source, cross-engine local LLM benchmark runner, hardware probe, correctness verifier, and public leaderboard**, live at [bench.vok.sh](https://bench.vok.sh).

Written end-to-end in [Vok](https://github.com/vok-sh/vok) (Apache-2.0) as a single native binary with zero Python dependencies.

## Features

- **Cross-Engine CLI Runner (`vokbench run`)**: Auto-discovers engine, version, model, quantization, KV cache, drafter, slots, context, and VRAM across **Vok**, **llama.cpp**, **Ollama**, **vLLM**, **SGLang**, **MLX**, **Basalt**, **seppia**, **PolyStrata**, **RustingStrata**, **Strata**, **ExLlamaV2/V3**, **TensorFold**, **Infernix**, and **TensorRT-LLM**, then runs standardized OpenAI SSE workloads (`suite-v1`: `quick`, `full`, or auto-scaling `swarm` up to `1,024` concurrent agents) with automatic `stream_options` fallback, live `/monitor/data` sampling, and TTFT/duration percentiles.
- **Native Live Studio, 1.0× Real-Time Video & Thumbnails (`--ui`, `--record`, `--thumb`)**: Zero-dependency live adaptive browser dashboard (auto-scales grid layout from `1×1` to `32×32` for any concurrency), 1.0× real-time 1080p H.264 MP4 recording via Chrome CDP + `ffmpeg`, and 1280×720 publication thumbnails rendered directly from verified run metrics.
- **Attested Official-Tool Submissions**: No manual raw-number web form. Every submission to the public leaderboard requires **GitHub authentication** (`read:user`, zero repository access) and a **4-layer live challenge attestation** (`POST /api/v1/challenge` single-use HMAC nonce, server wall-clock elapsed check, dynamic arithmetic/JSON/NIAH correctness gates, and SSE telemetry coherence), paired with **3× outlier auto-quarantine** and moderation review.
- **Automatic Config Deduplication & Version History**: Re-running the same configuration on the same `engine_version` updates the existing row in place (slot-key upsert). Upgrading to a new `engine_version` creates a distinct row, while the default leaderboard shows the latest version per config with an optional `"Show older versions"` view.
- **Explicit Provenance**: Official-tool runs display the authenticated GitHub `@username` and avatar; curated internet benchmarks (Reddit, GitHub, vendor reports) require an explicit source label and clickable source URL.
- **Automatic Hardware & Power Telemetry (`vokbench probe`)**: Detects OS, CPU, RAM, GPU vendor/model/architecture/VRAM/multi-GPU count, and live GPU wattage (`tok/s/W`) and temperature across Linux, macOS, and Windows.
- **Public Leaderboard & Engine Advisor (`vokbench serve`)**:
  - Zero-reload SPA morphing UI powered by `@vok/app` with fixed table geometry (zero scroll jump, zero column jitter)
  - One run explorer (**Runs Table** + **Hardware × Engine Matrix**) on the leaderboard and on every entity page
  - Entity pages with an index each: `/models/<slug>`, `/engines/<slug>`, `/gpus/<slug>`, and contributor pages `/users/<github-login>` (with the GitHub link)
  - One link rule: an entity name opens its page, a metric opens its run (`/runs/<id>`), an attribute (quant, workload, OS, backend, source) filters the current list
  - **Engine Advisor** (`/advisor`), **Methodology & API** (`/methodology`), and the official-tool **Submit** hub (`/submit`)
  - **Zero-Deploy DB Catalog Sync** (`vokbench sync <catalog.json>` / `/api/v1/admin/catalog`) so models, engines, hardware, and curated runs update live in SQLite without rebuilding or restarting the server

## Quick Start

### Install / Build from Source

Requires the open-source [Vok](https://github.com/vok-sh/vok) toolchain (`curl -fsSL https://vok.sh/install | sh`):

```sh
curl -fsSL https://bench.vok.sh/install.sh | sh
```

Or build directly from this repository:

```sh
git clone https://github.com/vok-sh/vokbench.git
cd vokbench
vok build --release main.vok -o vokbench
```

### 1. Probe Local Hardware

```sh
./vokbench probe
./vokbench probe --json
```

### 2. Sign In with GitHub (Required for Publishing)

```sh
# Browser GitHub OAuth sign-in (saves revocable gb_* token to ~/.config/vokbench/auth.json)
./vokbench login

# Or authenticate instantly using your existing GitHub CLI session (`gh auth token`)
./vokbench login --gh

# Inspect current login or sign out
./vokbench whoami
./vokbench logout
```

### 3. Benchmark Any OpenAI-Compatible Local LLM Server

```sh
# Local run only (no login required, auto-discovers engine, model, quant, and hardware)
./vokbench run --url http://127.0.0.1:8000 --suite quick --md

# Full suite + challenge-attested publish to bench.vok.sh
./vokbench run --url http://127.0.0.1:8000 --suite full --submit

# High-concurrency polyglot coding swarm (auto-scales to server slots, or pass --concs)
# with live 1.0x real-time 1080p MP4 recording + 1280x720 thumbnail in one command
./vokbench run --url http://127.0.0.1:8000 --suite swarm --record demo.mp4 --thumb thumb.png --out report.json --md

# Works out of the box with Ollama, llama.cpp, vLLM, SGLang, MLX, Vok, etc.
./vokbench run --url http://127.0.0.1:11434 --suite quick --submit
```

### 4. Run the Public Leaderboard Server Locally

```sh
./vokbench serve --port 8810 --db bench.db
# Open http://127.0.0.1:8810
```

## REST API

All `/api/*` endpoints include `Access-Control-Allow-Origin: *`:

| Method & Route | Description |
| --- | --- |
| `GET /api/v1/runs` | Filterable, sortable JSON leaderboard (`model`, `engine`, `gpu`, `user`, `os`, `backend`, `workload`, `verified`, `exact`, `versions`, `sort`); `model`, `engine`, `gpu`, and `user` take the keys of the entity page URLs |
| `POST /api/v1/challenge` | Issue a single-use HMAC live attestation challenge (nonce + dynamic correctness gates) |
| `POST /api/v1/runs` | Submit an attested CLI run batch (requires `Authorization: Bearer gb_...` + live challenge proof) |
| `POST /api/v1/ingest/monitor` | Submit an attested run from an inference `/monitor` console (requires GitHub `gb_...` token + live challenge proof) |
| `POST /api/v1/ingest` | Admin verified lab/CI batch ingestion |
| `GET /api/v1/admin/catalog` | Admin-only live DB catalog snapshot (models, engines, hardware, runs) |
| `POST /api/v1/admin/catalog` | Admin-only declarative DB catalog upsert/removal (`vokbench sync <catalog.json>`) with zero redeploy |
| `GET /api/v1/meta` | Canonical models, engines, workloads, and aggregate counts |
| `GET /api/v1/advisor?model=qwen4-35b-a3b` | Ranked engine recommendations with relative throughput and launch commands |
| `GET /api/v1/summary` | Compact hardware summary grouped by GPU/engine/model |
| `POST /api/v1/auth/github-token` | Exchange a GitHub OAuth / `gh` access token for a revocable VokBench `gb_*` API token |
| `POST /api/v1/auth/cli/start` | Start browser-mediated CLI GitHub login (`vokbench login`) |
| `POST /api/v1/runs/{id}/flag` | Submit an accuracy or abuse report |
| `POST /api/v1/runs/{id}/moderate` | Admin moderation (`verify`, `unverify`, `flag`, `remove`, `restore`) |

## Repository Layout

```text
vokbench/
├── main.vok               # Unified CLI & server entrypoint (serve, run, probe, login, whoami, logout)
├── data/
│   ├── engines.json       # Single source of truth for canonical engine slugs, aliases, lineage & metadata
│   └── catalog.json       # Declarative seed & curated benchmark catalog (same schema as /api/v1/admin/catalog)
├── common/
│   ├── engines.vok        # Shared engine registry loader & matcher backed by data/engines.json
│   ├── http_client.vok    # Shared HTTP/TLS JSON & URL request client
│   └── cdp.vok            # Chrome DevTools Protocol driver for Live Studio & browser E2E
├── workloads/suite_v1.vok # Versioned suite-v1 prompts (systems + 1,024-unique polyglot pool), dynamic suites, and correctness gates
├── cli/
│   ├── probe.vok          # Cross-platform OS/CPU/RAM/GPU/power/temperature detector
│   ├── engines.vok        # Runtime auto-discovery adapters over common/engines.vok
│   ├── auth_cli.vok       # Local ~/.config/vokbench/auth.json & GitHub browser/gh CLI login flow
│   ├── runner.vok         # OpenAI SSE streaming runner with live telemetry sampling, percentiles, and attestation
│   ├── studio.vok         # Unified Live Studio: adaptive web UI (--ui), 1.0x MP4 recorder (--record), and thumbnailer (--thumb)
│   └── report.vok         # Canonical JSON report encoder, Markdown renderer, attested batch submitter
├── web/
│   ├── schema.vok         # Normalized VokModel @Table definitions & physics-based run classification
│   ├── attest.vok         # 4-layer HMAC challenge, elapsed wall-time, dynamic gate & telemetry verifier
│   ├── auth.vok           # GitHub-only OAuth 2.0 (read:user), signed sessions, revocable gb_* API tokens
│   ├── normalize.vok      # Canonical slug/text hygiene, slot-key hashing & DB-aware run classification
│   ├── catalog.vok        # Declarative JSON catalog sync & round-trip exporter (/api/v1/admin/catalog)
│   ├── seed.vok           # Compile-time loader applying data/engines.json + data/catalog.json via applyCatalog
│   ├── store.vok          # Bootstrap, JSON/JSONL import, slot-key upsert, outlier flagging, moderation
│   ├── snapshot.vok       # DB snapshot loader, formatters, entity index/pages & version-collapsed run filter
│   ├── analytics.vok      # Hardware × Engine matrix, Pareto frontier, peer runs & Engine Advisor ranking
│   ├── query.vok          # Public read-query facade & compiler-native JSON wire serializers
│   ├── http.vok           # VokApp Server.shell/page SPA routes, REST API, CORS, rate limiting, /install.sh
│   ├── layout.vhtml       # VokBench chrome inside VokApp SPA shell + light/dark SVG logos
│   ├── views/             # Modular SSR views (leaderboard, explorer, advisor, detail, pages, format)
│   ├── style.css          # Responsive design system with fixed table column geometry (zero jitter)
│   └── logo-{light,dark}.svg, mark.svg # Official VokBench vector brand assets
├── tests/                 # Unit, CLI mock-server, and real Chrome CDP browser E2E tests
└── docs/                  # Suite methodology and self-hosting guide
```

## Testing

```sh
vok check main.vok tests/server.test.vok tests/cli.test.vok tests/browser_e2e.vok
vok test tests/server.test.vok tests/cli.test.vok
VOK_BROWSER=/usr/bin/google-chrome vok run tests/browser_e2e.vok
```

## License

Apache-2.0 — see [LICENSE](LICENSE).
