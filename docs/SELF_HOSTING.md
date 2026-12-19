# Self-Hosting VokBench

VokBench compiles into a single static native binary backed by SQLite (via `@vok/model/data`) with zero external runtime dependencies.

## 1. Build

```sh
vok build --release main.vok -o vokbench
```

## 2. Environment Variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `VOKBENCH_ORIGIN` | `http://127.0.0.1:8810` | Public external origin (use `https://...` in production to enable `__Host-` secure cookies) |
| `VOKBENCH_LISTEN` | `127.0.0.1` | Bind address (`0.0.0.0` behind a reverse proxy) |
| `VOKBENCH_PORT` | `8810` | Listen port |
| `VOKBENCH_DB` | `bench.db` | SQLite database file path |
| `VOKBENCH_IMPORT_FILE` | *(empty)* | Optional JSON or NDJSON file imported idempotently on startup |
| `VOKBENCH_SECRET` | *(ephemeral random)* | Secret string hashed via SHA-256 to sign sessions, OAuth state, and live challenge nonces |
| `VOKBENCH_GITHUB_CLIENT_ID` | *(empty)* | GitHub OAuth App Client ID (enables browser `"Sign in with GitHub"` and `vokbench login`) |
| `VOKBENCH_GITHUB_CLIENT_SECRET` | *(empty)* | GitHub OAuth App Client Secret |
| `VOKBENCH_ADMINS` | *(empty)* | Comma-separated lowercase GitHub usernames allowed to access `/moderate` and add curated benchmarks |
| `VOKBENCH_INGEST_TOKEN` | *(empty)* | Bearer token authorizing `POST /api/v1/ingest` verified lab/CI imports |

## 3. GitHub Authentication Setup

Create a standard **GitHub OAuth App** with:

- **Application name**: `VokBench` (or your instance name)
- **Homepage URL**: `${VOKBENCH_ORIGIN}` (e.g. `https://bench.vok.sh`)
- **Authorization callback URL**: `${VOKBENCH_ORIGIN}/auth/callback`

VokBench requests only the minimal `read:user` scope (zero repository access). It verifies the GitHub profile server-side over TLS, sets an HMAC-signed `HttpOnly; SameSite=Lax` cookie (`__Host-bench` on HTTPS), and issues revocable personal `gb_*` API tokens for `vokbench` CLI and local `/monitor` submissions.

Even before browser OAuth credentials are configured, CLI users can authenticate via `vokbench login --gh` (which verifies their existing GitHub CLI token directly against `https://api.github.com/user` server-side).

## 4. Systemd & Reverse Proxy Example

```ini
[Unit]
Description=VokBench Leaderboard Server
After=network-online.target

[Service]
User=vokbench
WorkingDirectory=/var/lib/vokbench
EnvironmentFile=/etc/vokbench/vokbench.env
ExecStart=/usr/local/bin/vokbench serve
Restart=always
RestartSec=2

[Install]
WantedBy=multi-user.target
```

Place Caddy, Traefik, or nginx in front of `127.0.0.1:8810` for HTTPS termination. Health check endpoint: `GET /health`.
