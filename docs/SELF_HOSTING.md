# Self-Hosting GizBench

GizBench compiles into a single static native binary backed by SQLite (via `@giz/model/data`) with zero external runtime dependencies.

## 1. Build

```sh
giz build --release main.giz -o gizbench
```

## 2. Environment Variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `GIZBENCH_ORIGIN` | `http://127.0.0.1:8810` | Public external origin (use `https://...` in production to enable `__Host-` secure cookies) |
| `GIZBENCH_LISTEN` | `127.0.0.1` | Bind address (`0.0.0.0` behind a reverse proxy) |
| `GIZBENCH_PORT` | `8810` | Listen port |
| `GIZBENCH_DB` | `bench.db` | SQLite database file path |
| `GIZBENCH_IMPORT_FILE` | *(empty)* | Optional JSON or NDJSON file imported idempotently on startup |
| `GIZBENCH_SECRET` | *(ephemeral random)* | Secret string hashed via SHA-256 to sign sessions, OAuth state, and live challenge nonces |
| `GIZBENCH_GITHUB_CLIENT_ID` | *(empty)* | GitHub OAuth App Client ID (enables browser `"Sign in with GitHub"` and `gizbench login`) |
| `GIZBENCH_GITHUB_CLIENT_SECRET` | *(empty)* | GitHub OAuth App Client Secret |
| `GIZBENCH_ADMINS` | *(empty)* | Comma-separated lowercase GitHub usernames allowed to access `/moderate` and add curated benchmarks |
| `GIZBENCH_INGEST_TOKEN` | *(empty)* | Bearer token authorizing `POST /api/v1/ingest` verified lab/CI imports |

## 3. GitHub Authentication Setup

Create a standard **GitHub OAuth App** with:

- **Application name**: `GizBench` (or your instance name)
- **Homepage URL**: `${GIZBENCH_ORIGIN}` (e.g. `https://bench.gizstack.com`)
- **Authorization callback URL**: `${GIZBENCH_ORIGIN}/auth/callback`

GizBench requests only the minimal `read:user` scope (zero repository access). It verifies the GitHub profile server-side over TLS, sets an HMAC-signed `HttpOnly; SameSite=Lax` cookie (`__Host-bench` on HTTPS), and issues revocable personal `gb_*` API tokens for `gizbench` CLI and local `/monitor` submissions.

Even before browser OAuth credentials are configured, CLI users can authenticate via `gizbench login --gh` (which verifies their existing GitHub CLI token directly against `https://api.github.com/user` server-side).

## 4. Systemd & Reverse Proxy Example

```ini
[Unit]
Description=GizBench Leaderboard Server
After=network-online.target

[Service]
User=gizbench
WorkingDirectory=/var/lib/gizbench
EnvironmentFile=/etc/gizbench/gizbench.env
ExecStart=/usr/local/bin/gizbench serve
Restart=always
RestartSec=2

[Install]
WantedBy=multi-user.target
```

Place Caddy, Traefik, or nginx in front of `127.0.0.1:8810` for HTTPS termination. Health check endpoint: `GET /health`.
