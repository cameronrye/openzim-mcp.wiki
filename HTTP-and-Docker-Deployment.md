# HTTP and Docker Deployment

> **⚠️ Pending v2.0.0 review.** This page was last refreshed for v1.0 and uses `:1.0.0` docker image tags in examples. For v2.0.0 deployments use `ghcr.io/cameronrye/openzim-mcp:2.0.0` (or `:latest`). The HTTP transport, bearer-token auth, CORS allow-list, health probes (`/healthz`, `/readyz`), and image entrypoint are unchanged. For the current docker-compose reference see [docs/deployment.md in the repo](https://github.com/cameronrye/openzim-mcp/blob/main/docs/deployment.md). For the v1 → v2 tool-surface change see the [API Reference](API-Reference) and the [migration table](https://github.com/cameronrye/openzim-mcp/blob/main/CHANGELOG.md#migrating-from-v1x--v2-beta).

How to run OpenZIM MCP as a long-running networked service. Covers the streamable HTTP transport, the published Docker image, and operational concerns (TLS, reverse proxy, health probes, systemd).

> **Source of truth:** [openzim_mcp/http_app.py](https://github.com/cameronrye/openzim-mcp/blob/main/openzim_mcp/http_app.py) and [Dockerfile](https://github.com/cameronrye/openzim-mcp/blob/main/Dockerfile).

## When to use HTTP vs stdio

| Transport | Use case |
|-----------|----------|
| `stdio` (default) | Local desktop MCP hosts (Claude Desktop, Inspector, MCP-aware editors). The host owns the process lifetime. |
| `http` (streamable HTTP) | Long-running service. Multiple clients, possibly across the network. Bearer-token auth, CORS, health probes. |
| `sse` (legacy) | Older clients that haven't migrated to streamable HTTP. **Loopback only** — no auth middleware. |

The rest of this page assumes `--transport http`.

## Quick start (no Docker)

```bash
export OPENZIM_MCP_AUTH_TOKEN="$(openssl rand -hex 32)"
openzim-mcp --transport http --host 127.0.0.1 --port 8000 /srv/zim
```

This binds the loopback interface only. Put a TLS-terminating reverse proxy in front for external access. The server **refuses to bind a non-loopback host without an auth token** as a safe default.

## Quick start (Docker)

```bash
docker run --rm -p 8000:8000 \
  -v /srv/zim:/data:ro \
  -e OPENZIM_MCP_AUTH_TOKEN="$(openssl rand -hex 32)" \
  ghcr.io/cameronrye/openzim-mcp:1.0.0
```

The published image:

- Multi-arch: `linux/amd64`, `linux/arm64`
- Non-root: runs as `appuser` (uid 10001, gid 10001)
- Built-in healthcheck: `curl -fsS http://localhost:8000/readyz`
- Default env: `OPENZIM_MCP_TRANSPORT=http`, `OPENZIM_MCP_HOST=0.0.0.0`, `OPENZIM_MCP_PORT=8000`
- Entrypoint: `python -m openzim_mcp /data` (mount your ZIM directory at `/data`)

The image binds `0.0.0.0` by default; the safe-default check requires `OPENZIM_MCP_AUTH_TOKEN` for that bind. To run without a token, override `-e OPENZIM_MCP_HOST=127.0.0.1`.

## Authentication

Bearer-token auth via `BearerTokenAuthMiddleware`:

- Set `OPENZIM_MCP_AUTH_TOKEN` (env only — never put it in a config file).
- Stored as a pydantic `SecretStr` — value never appears in `repr()`, logs, or `get_server_configuration` output.
- Comparison is timing-safe (`hmac.compare_digest`).
- The attempted token is **never logged**.
- `/healthz` and `/readyz` are exempt.
- `OPTIONS /mcp` is **not** exempt — the deliberately-closed preflight bypass means OPTIONS requests must also carry a valid `Authorization: Bearer ...`.

Client request format:

```http
POST /mcp HTTP/1.1
Host: openzim-mcp.example
Authorization: Bearer <YOUR_TOKEN>
Content-Type: application/json
Mcp-Session-Id: <session-id-if-resuming>

{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}
```

Failures return `401 {"error":"unauthorized"}` with `WWW-Authenticate: Bearer`.

## CORS

For browser clients, set `OPENZIM_MCP_CORS_ORIGINS` to an explicit JSON list:

```bash
export OPENZIM_MCP_CORS_ORIGINS='["https://app.example.com","https://other.example.com"]'
```

- Wildcard `"*"` is **rejected at startup** — including whitespace-padded variants like `" * "`. There is no opt-out.
- `Mcp-Session-Id` is in `allow_headers` and `expose_headers` so streamable-HTTP clients can resume sessions across CORS preflight.
- CORS is the *outer* middleware layer (LIFO add order) so a 401 from auth still carries `Access-Control-Allow-Origin` headers — browsers see "401 unauthorized" instead of an opaque CORS error.
- Allowed methods: `GET`, `POST`, `OPTIONS`.

## Safe-default startup matrix

`check_safe_startup()` refuses to start in two cases:

| Transport | Host | Token | Result |
|-----------|------|-------|--------|
| `http` | loopback (`127.0.0.1`/`::1`/resolved `localhost`) | unset | OK |
| `http` | loopback | set | OK |
| `http` | non-loopback | unset | **REFUSE** |
| `http` | non-loopback | set | OK |
| `sse` | loopback | (any) | OK |
| `sse` | non-loopback | (any) | **REFUSE** (no auth middleware in SSE path) |

If `host=localhost` and `/etc/hosts` maps `localhost` away from `127.0.0.1`, the server emits a `UserWarning` and treats the host as public — which then triggers the safe-default refusal.

## Health endpoints

| Endpoint | Purpose | Auth | Response |
|----------|---------|------|----------|
| `/healthz` | Liveness — process is up, event loop responsive | exempt | `200 {"status":"ok"}` |
| `/readyz` | Readiness — at least one allowed dir is readable | exempt | `200 {"status":"ready"}` or `503 {"status":"not_ready","reason":"no readable allowed directories"}` |

Both endpoints are CORS-friendly and safe to wire into Kubernetes probes, Docker `HEALTHCHECK`, systemd `WatchdogSec`, or external uptime monitors.

```bash
curl -fsS http://localhost:8000/healthz
# {"status":"ok"}

curl -fsS http://localhost:8000/readyz
# {"status":"ready"}
```

## Resource subscriptions over HTTP

The polling watcher (`MtimeWatcher`) is started via a wrapped lifespan handler so it works under streamable HTTP (FastMCP supplies its own lifespan; `add_event_handler('startup', …)` is silently a no-op).

- `OPENZIM_MCP_SUBSCRIPTIONS_ENABLED=false` skips the watcher entirely.
- `OPENZIM_MCP_WATCH_INTERVAL_SECONDS` (default 5, range 1-60) controls poll cadence.
- A subscriber that doesn't respond within 5 seconds is treated as dead and evicted from the registry — the fan-out is concurrent, so one hung subscriber doesn't delay others.

See [Resources, Prompts, and Subscriptions](Resources-Prompts-Subscriptions) for client-side examples.

## Reverse proxy / TLS

There is no built-in TLS. Terminate at a reverse proxy.

### Caddy

```caddy
openzim-mcp.example.com {
    reverse_proxy 127.0.0.1:8000
}
```

Caddy auto-provisions Let's Encrypt certs and forwards `Authorization`, `Mcp-Session-Id`, and `Content-Type` by default.

### nginx

```nginx
server {
    listen 443 ssl http2;
    server_name openzim-mcp.example.com;
    ssl_certificate     /etc/letsencrypt/live/openzim-mcp.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/openzim-mcp.example.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Authorization $http_authorization;
        proxy_pass_header Mcp-Session-Id;
        proxy_buffering off;       # Streamable HTTP is long-poll friendly
        proxy_read_timeout 300s;
    }
}
```

### Traefik

```yaml
http:
  routers:
    openzim-mcp:
      rule: "Host(`openzim-mcp.example.com`)"
      entryPoints: [websecure]
      tls:
        certResolver: letsencrypt
      service: openzim-mcp
  services:
    openzim-mcp:
      loadBalancer:
        servers:
          - url: "http://127.0.0.1:8000"
```

## systemd unit

```ini
[Unit]
Description=OpenZIM MCP
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=openzim-mcp
Group=openzim-mcp
Environment=OPENZIM_MCP_TRANSPORT=http
Environment=OPENZIM_MCP_HOST=127.0.0.1
Environment=OPENZIM_MCP_PORT=8000
Environment=OPENZIM_MCP_CACHE__PERSISTENCE_ENABLED=true
EnvironmentFile=/etc/openzim-mcp/secrets.env   # OPENZIM_MCP_AUTH_TOKEN, etc.
ExecStart=/usr/local/bin/openzim-mcp /srv/zim
Restart=on-failure
RestartSec=5

# Hardening
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
PrivateDevices=yes
ProtectKernelTunables=yes
ProtectKernelModules=yes
ProtectControlGroups=yes
ReadOnlyPaths=/srv/zim
ReadWritePaths=/var/cache/openzim-mcp

[Install]
WantedBy=multi-user.target
```

## docker-compose example

```yaml
services:
  openzim-mcp:
    image: ghcr.io/cameronrye/openzim-mcp:1.0.0
    restart: unless-stopped
    ports:
      - "127.0.0.1:8000:8000"
    volumes:
      - /srv/zim:/data:ro
      - openzim-cache:/home/appuser/.cache/openzim-mcp
    environment:
      - OPENZIM_MCP_AUTH_TOKEN=${OPENZIM_MCP_AUTH_TOKEN}
      - OPENZIM_MCP_CORS_ORIGINS=["https://app.example.com"]
      - OPENZIM_MCP_CACHE__PERSISTENCE_ENABLED=true
      - OPENZIM_MCP_CACHE__MAX_SIZE=500
      - OPENZIM_MCP_RATE_LIMIT__REQUESTS_PER_SECOND=20
    healthcheck:
      test: ["CMD", "curl", "-fsS", "http://localhost:8000/readyz"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 10s

volumes:
  openzim-cache:
```

The image already declares `HEALTHCHECK` in the Dockerfile, but compose needs an explicit block to surface status to `docker ps`.

## Kubernetes example

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: openzim-mcp
spec:
  replicas: 2
  selector:
    matchLabels: { app: openzim-mcp }
  template:
    metadata:
      labels: { app: openzim-mcp }
    spec:
      containers:
        - name: openzim-mcp
          image: ghcr.io/cameronrye/openzim-mcp:1.0.0
          ports:
            - containerPort: 8000
          env:
            - name: OPENZIM_MCP_HOST
              value: "0.0.0.0"
            - name: OPENZIM_MCP_AUTH_TOKEN
              valueFrom:
                secretKeyRef:
                  name: openzim-mcp-auth
                  key: token
            - name: OPENZIM_MCP_CACHE__MAX_SIZE
              value: "500"
          volumeMounts:
            - name: zim-data
              mountPath: /data
              readOnly: true
          livenessProbe:
            httpGet: { path: /healthz, port: 8000 }
            periodSeconds: 30
          readinessProbe:
            httpGet: { path: /readyz, port: 8000 }
            periodSeconds: 10
          resources:
            requests: { memory: "256Mi", cpu: "100m" }
            limits:   { memory: "1Gi",   cpu: "1000m" }
      volumes:
        - name: zim-data
          persistentVolumeClaim:
            claimName: zim-archives
```

Each replica has its own in-memory cache. Persistent cache on shared storage is *not* recommended unless you handle concurrent-writer issues at the storage layer (the on-disk cache uses simple file rewrites).

## Hardening checklist

- [ ] Bind to a specific interface, not `0.0.0.0`, unless behind a reverse proxy that already restricts ingress.
- [ ] Set `OPENZIM_MCP_AUTH_TOKEN` to a high-entropy value (`openssl rand -hex 32`).
- [ ] Set `OPENZIM_MCP_CORS_ORIGINS` to the explicit list of allowed origins (never `*`).
- [ ] Terminate TLS at a reverse proxy.
- [ ] Run as a non-root user (Docker image already does this).
- [ ] Mount ZIM directories read-only.
- [ ] Tune `OPENZIM_MCP_RATE_LIMIT__REQUESTS_PER_SECOND` for your client load.
- [ ] Wire `/healthz` and `/readyz` into your platform's health-check tooling.
- [ ] Subscribe alerting to repo Security Advisories.

## Troubleshooting

See [Troubleshooting → HTTP Transport Issues](Troubleshooting-Guide#http-transport-issues) for: auth refusal, SSE loopback-only, 401 errors, CORS errors, `/etc/hosts` remap, health endpoint behavior.

---

**Configuration reference?** [Configuration Guide](Configuration-Guide). **Security model?** [Security Best Practices](Security-Best-Practices). **Performance tuning?** [Performance Optimization Guide](Performance-Optimization-Guide).
