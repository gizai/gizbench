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
| `GIZBENCH_SECRET` | *(ephemeral random)* | Secret string hashed via SHA-256 to sign session and OAuth flow cookies |
| `GIZBENCH_OIDC_ISSUER` | *(disabled)* | OpenID Connect issuer URL (e.g. `https://gizstack.com`) |
| `GIZBENCH_OIDC_AUTHORIZE` | `${ISSUER}/oauth/authorize` | OIDC authorization endpoint |
| `GIZBENCH_OIDC_TOKEN` | `${ISSUER}/oauth/token` | OIDC token endpoint |
| `GIZBENCH_OIDC_CLIENT_ID` | *(empty)* | OIDC client ID |
| `GIZBENCH_OIDC_CLIENT_SECRET` | *(empty)* | OIDC client secret (optional for public PKCE clients) |
| `GIZBENCH_ADMINS` | *(empty)* | Comma-separated lowercase admin email allowlist for `/moderate` |
| `GIZBENCH_INGEST_TOKEN` | *(empty)* | Bearer token authorizing `POST /api/v1/ingest` verified lab/CI imports |

## 3. OIDC Single Sign-On

Register redirect URI `${GIZBENCH_ORIGIN}/auth/callback` with your OIDC provider (PKCE `S256`, `authorization_code`, scopes `openid email profile`). GizBench exchanges the authorization code server-side over TLS, verifies `iss`, `aud`, `exp`, `nonce`, and `email_verified`, and issues an HMAC-signed `HttpOnly; SameSite=Lax` cookie (`__Host-bench` on HTTPS).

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
