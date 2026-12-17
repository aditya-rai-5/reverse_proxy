# Reverse Proxy in Go

An HTTP reverse proxy written in Go, with path-based routing, five load balancing algorithms, backend health checks, safe retries, circuit breakers, rate limiting, HTTPS termination, and Prometheus metrics.

Start with the Docker demo for mock backends and monitoring, or run the proxy locally against your own upstream services.

## Contents

- [Features](#features)
- [Current limitations](#current-limitations)
- [Project structure](#project-structure)
- [Architecture](#architecture)
- [Quick start: Docker demo](#quick-start-docker-demo)
- [Run locally](#run-locally)
- [Configuration](#configuration)
- [Retry safety](#retry-safety)
- [HTTPS](#https)
- [Health and monitoring](#health-and-monitoring)
- [Troubleshooting](#troubleshooting)
- [Development](#development)
- [License](#license)

## Features

- Longest-prefix routing with path boundaries: `/api` matches `/api/users`, but not `/apikeys`.
- Prefix stripping and regular expression path rewriting.
- Round-robin, weighted round-robin, least connections, IP hash, and cookie-based sticky sessions.
- Background health checks, automatic backend failover, and per-backend circuit breakers.
- Global and per-route token bucket rate limits with HTTP `429` and `Retry-After` responses.
- Client-IP resolution with explicit trusted-proxy CIDRs.
- Configurable retries with bounded body buffering and `Idempotency-Key` safeguards for write methods.
- HTTPS using certificate files or automatic Let's Encrypt certificates.
- `/livez`, `/readyz`, `/healthz`, and Prometheus `/metrics` on a separate, IP-restricted management listener.
- JSON completion logs, hot reload on `SIGHUP`, and graceful shutdown on `SIGINT`/`SIGTERM`.

## Current limitations

- **Not supported:** WebSocket/CONNECT tunnels, request and response trailers, validated gRPC, backend base paths or queries in backend URLs.
- **Single process:** rate limits, health, and breaker state are in memory and local to each instance.
- **No hard caps** on upload size, concurrent retry buffers, or tracked rate-limit clients.
- **Management security** is a direct-peer IP allowlist only, without authentication or TLS.
- **Sticky cookies** have no `Secure`, `SameSite`, or expiry attributes.
- **Partial responses:** if copying a response fails after headers are sent, the connection is aborted and the request is not retried.
- Encoded path separators such as `%2F` are decoded during forwarding.

Report reproducible bugs using the [contribution guide](CONTRIBUTING.md#report-a-bug-or-propose-a-feature).

## Project structure

```text
main.go                 Startup, middleware, signals, and shutdown
server.go               HTTP/HTTPS listeners and redirects
health.go               Aggregate backend status endpoint
management.go           Dedicated listener, access control, and readiness
reload.go               Configuration generations and resource cleanup
config/                 YAML settings, defaults, and validation
router/                 Route matching, rewrites, and retry eligibility
proxy/                  Forwarding, body replay, and request observations
clientip/               Trusted-proxy client-IP resolution
loadbalancer/           Five backend-selection algorithms
circuitbreaker/         Application failure and recovery state
healthcheck/            Periodic backend HTTP probes
ratelimit/              In-memory per-IP token buckets
metrics/                Prometheus text exposition
config.yaml             Local upstream example
demo/config.yaml        Docker demo routes
prometheus/, grafana/   Scraping and dashboard provisioning
```

Tests live beside their implementation. Direct dependencies: `gopkg.in/yaml.v3`, `golang.org/x/time/rate`, and `golang.org/x/crypto/acme/autocert`.

## Architecture

### System overview

The proxy is a single Go process that runs up to three listeners. Application traffic and management traffic never share a port.

```mermaid
flowchart LR
    client([Clients]) -->|HTTP :port or HTTPS :https_port| app[Application listener]
    client -.->|HTTP :http_port, TLS only| redirect["Redirect / ACME listener<br/>308 to HTTPS"]
    ops([Probes and Prometheus]) -->|HTTP 127.0.0.1:9091| mgmt["Management listener<br/>CIDR allowlist"]

    subgraph proc [reverse_proxy process]
        app --> rt["runtimeHandler<br/>(reload.go)"]
        mgmt --> rt
        rt --> gen["Active configuration generation<br/>router, load balancers, breakers,<br/>limiters, metrics, health probes"]
    end

    gen -->|forwarded requests| b1[(Backend A)]
    gen -->|forwarded requests| b2[(Backend B)]
    gen -.->|GET health_check.path| b1
    gen -.->|GET health_check.path| b2
```

| Listener | Address | Serves | Timeouts |
| --- | --- | --- | --- |
| Application | `:port`, or `:https_port` with TLS | Proxied routes | `server.*` settings; no body or write deadline |
| Redirect / ACME | `:http_port` (TLS only) | `308` to HTTPS, plus HTTP-01 challenges with `auto_cert` | Same as application |
| Management | `management.address` (default `127.0.0.1:9091`) | `/livez`, `/readyz`, `/healthz`, `/metrics` | 5s header, 10s write, 30s idle |

### Request lifecycle

```mermaid
flowchart TD
    A[Incoming request] --> B["runtimeHandler<br/>pins the current generation"]
    B --> C["CompletionLogging<br/>one JSON line on stdout"]
    C --> D["http.ServeMux<br/>path canonicalization"]
    D --> E{"Global rate limit<br/>per client IP"}
    E -->|exceeded| E429[429 + Retry-After]
    E -->|allowed| F{"Router.Match<br/>longest prefix"}
    F -->|no route| F502[502 no upstream route]
    F --> G["Apply total_timeout<br/>context and read deadline"]
    G --> H{"Route rate limit"}
    H -->|exceeded| H429[429 + Retry-After]
    H --> I{"Retry eligible?<br/>method, Idempotency-Key, retries > 0"}
    I -->|yes| J["Buffer body up to<br/>max_request_body_bytes"]
    I -->|no| K
    J --> K["Attempt loop"]
    K --> L["LoadBalancer.SelectExcluding<br/>healthy, breaker permits, not yet tried"]
    L -->|none on first attempt| L503[503 all backends unhealthy]
    L --> M["forward: rewrite path, clean headers,<br/>per-attempt timeout, RoundTrip"]
    M -->|502/504, transport error, timeout| N{"Attempts left?"}
    N -->|yes| K
    N -->|no| O[502 or 504]
    M -->|any other status| P["Stream response to client<br/>(flush per chunk for SSE)"]
```

- **Generation pinning:** each request keeps the configuration it started with, even if a reload happens mid-request.
- **Selection** (`loadbalancer/`) skips backends that are probe-unhealthy, have an open breaker, or were already tried for this request.
- **Forwarding** (`proxy/proxy.go`) strips hop-by-hop headers, `Connection`-named headers, trailers, `Forwarded`, and `X-Real-IP`. It then sets `X-Forwarded-For`, `X-Forwarded-Proto`, and `X-Forwarded-Host`.
- **Retries** happen only after `502`, `504`, connection errors, or per-attempt timeouts. Other responses, including `500` and `503`, go straight to the client.
- **Breaker accounting:** responses below `500` count as success, while `5xx` and transport errors count as failures. Client cancellation counts as neither.

### Circuit breaker states

Each backend in each route has its own breaker:

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: consecutive failures >= failure_threshold
    Open --> HalfOpen: cooldown elapsed (checked lazily)
    HalfOpen --> Closed: recovery request succeeds (status below 500)
    HalfOpen --> Open: recovery request fails
    note right of HalfOpen: exactly one request admitted at a time
```

Health probes and breakers are independent: probes set `healthy`, breakers react only to real traffic, and a successful probe never closes a breaker. A backend gets traffic only when it is healthy and its breaker is not open.

### Configuration generations and hot reload

All per-configuration state lives in a **generation**: the router, load balancers, breakers, rate limiters, metrics, and health probes.

```mermaid
sequenceDiagram
    participant Op as Operator
    participant Main as main loop
    participant RT as runtimeHandler
    participant Old as Generation N
    participant New as Generation N+1
    Op->>Main: SIGHUP
    Main->>Main: config.Load + validate
    alt invalid, or listener/TLS/management changed
        Main-->>Op: log "reload rejected", N stays active
    else valid
        Main->>New: build router, LBs, limiters, metrics, start probes
        Main->>RT: swap current pointer to N+1
        RT->>Old: cancel probes
        Old-->>Old: wait for in-flight requests, then stop limiters, close idle conns
    end
```

A reload therefore resets health, breaker, balancer, limiter, and metrics state. On `SIGINT`/`SIGTERM`, `/readyz` returns `503` and all listeners drain within a shared 10-second deadline.

### Responses generated by the proxy

| Status | When |
| --- | --- |
| `400` | A retry-eligible request body could not be read |
| `429` | Global or route rate limit exceeded; includes `Retry-After` |
| `502` | No route matched, or every attempt ended in an upstream error |
| `503` | No backend is healthy with an available breaker |
| `504` | All attempts timed out, or `total_timeout` expired before headers were sent |

`499` appears in logs and metrics for client cancellation. All other status codes come from the upstream.

## Quick start: Docker demo

Requires Docker with the Compose plugin:

```bash
git clone https://github.com/aditya-rai-5/reverse_proxy.git
cd reverse_proxy
docker compose up --build
```

The stack starts the proxy (using [demo/config.yaml](demo/config.yaml)), three mock backends, Prometheus, Grafana, and a traffic generator.

```bash
curl -i http://localhost:8080/api/demo        # load balanced
curl -i http://localhost:8080/limited/demo    # rate limited
curl -i http://localhost:8080/breaker/demo    # circuit breaker trips
curl -i http://127.0.0.1:9091/healthz
curl http://127.0.0.1:9091/metrics
```

- Prometheus: [localhost:9090](http://localhost:9090)
- Grafana: [localhost:3000](http://localhost:3000), login **admin / demo**, dashboard **Reverse Proxy → Reverse Proxy Demo**

Backend3 deliberately returns `502` while its `/health` stays up, so `/breaker` keeps tripping its circuit; `/healthz` and `/readyz` may report `503` because of it.

Stop with `docker compose down`; add `-v` to also delete Prometheus and Grafana data. The Grafana credentials are demo-only, and ports `8080`, `9090`, and `3000` are published on all interfaces.

## Run locally

Requires **Go 1.27.1 or newer** (see [go.mod](go.mod)).

1. Start your upstream HTTP services. Each should answer the health-check path (default `/health`) with `2xx`.
2. Point [config.yaml](config.yaml) at them. The checked-in example uses local ports `9000`–`9008`.
3. Run the proxy:

   ```bash
   go run .
   curl -i http://localhost:8080/api/users
   curl -i http://127.0.0.1:9091/healthz
   ```

To build a binary: `go build . && ./reverse_proxy`.

## Configuration

```bash
./reverse_proxy                           # uses ./config.yaml
./reverse_proxy --config ./demo/config.yaml
./reverse_proxy --config ./config.yaml --check-config   # validate and exit
kill -HUP <proxy-pid>                     # reload after editing
```

- `--check-config` validates the file, including TLS certificate/key pairs, without starting anything.
- `SIGHUP` reloads routes, backends, limits, retry policies, trusted proxies, and health checks. Invalid files are rejected and the old configuration stays active. Changes to `port`, `server`, `management`, or `tls` require a restart. With `go run`, signal the binary's PID, not the parent.
- Validation is strict: unknown fields, duplicate keys, and multiple YAML documents are rejected. Paths must start with `/` and contain no queries, percent escapes, dot segments, or repeated slashes. Route paths must be unique.
- Backends must be HTTP(S) origin URLs (no credentials, path, query, or fragment) and unique within a route.

Example:

```yaml
port: 8080
max_request_body_bytes: 10485760 # 10 MiB retry buffer per eligible request

server:
  read_header_timeout: 5s
  idle_timeout: 60s
  max_header_bytes: 1048576

health_check:
  path: /health
  interval: 10s
  timeout: 5s

rate_limit:
  requests_per_minute: 60
  burst: 10

routes:
  - path: /api
    strip_prefix: /api
    algorithm: weighted_round_robin
    retries: 1
    retry_methods: [GET, HEAD, OPTIONS]
    timeout: 3s
    total_timeout: 10s
    circuit_breaker:
      failure_threshold: 5
      cooldown: 10s
    backends:
      - url: http://localhost:9001
        weight: 2
      - url: http://localhost:9002
        weight: 1
```

Here `/api/users` reaches an upstream as `/users`. Unmatched paths return `502`; add a `path: /` route for a catch-all.

### Routing and load balancing

Routes match by longest path prefix on a path boundary, regardless of YAML order. A route ending in `/` (such as `/api/`) matches descendants but not the bare path. Prefix stripping runs before regex rewriting:

```yaml
rewrite:
  pattern: '^/legacy/(.*)$'
  replacement: '/v2/$1'   # /legacy/users -> /v2/users
```

| `algorithm` | Behavior |
| --- | --- |
| `round_robin` | Rotates across healthy backends. Default. |
| `weighted_round_robin` | Smooth weighted rotation. Missing `weight` is `1`. Chosen automatically if `algorithm` is omitted and any weight exceeds `1`. |
| `least_conn` | Fewest active requests. |
| `ip_hash` | Hash of client IP over currently available backends; health changes can remap clients. |
| `sticky` | Cookie-based affinity (`Path=/`, `HttpOnly`). `cookie_name` defaults to `SERVERID`; use a distinct name per route. |

### Defaults

| Setting | Default | Notes |
| --- | --- | --- |
| `port` | required | HTTP port without TLS. |
| `server.read_header_timeout` | `5s` | Also bounds the TLS handshake. |
| `server.idle_timeout` | `60s` | Keep-alive idle time. |
| `server.max_header_bytes` | `1048576` | 1 MiB. |
| `management.address` | `127.0.0.1:9091` | Literal IP, separate port. |
| `management.allowed_cidrs` | loopback | Required for non-loopback binds. |
| `max_request_body_bytes` | `10485760` | Retry buffer limit, **not** upload limit. Larger bodies stream once without retries. |
| `health_check` | `/health`, `10s`, `5s` | Path, interval, timeout. Probes hit the backend origin with no rewriting; non-`2xx` is unhealthy. |
| route `timeout` | none | Per-attempt upstream timeout. |
| route `total_timeout` | none | Whole-request budget: body buffering, all attempts, and response delivery (including SSE). |
| route `circuit_breaker` | `5` failures, `10s` cooldown | Always active. |
| `rate_limit.requests_per_minute` | disabled | Per client IP. `burst` defaults to `1`. A route `rate_limit` applies in addition to the global one. |

### Client IP and trusted proxies

By default, clients are identified by the direct connection peer, and forwarding headers are ignored. Behind an ingress you control, list its source addresses:

```yaml
trusted_proxies:
  - "10.20.0.5/32" # Replace with your ingress proxy's source address.
```

Only trusted peers may supply `X-Forwarded-For`. The chain is walked right to left, and the first untrusted address is the client. `X-Real-IP` and `Forwarded` are never trusted. Keep the list narrow: trusting a whole subnet lets anyone in it spoof client IPs. Without trust, all clients behind an ingress share one rate-limit bucket.

The upstream receives a single sanitized `X-Forwarded-For` address. `X-Forwarded-Proto` always reflects the connection into this proxy (`https` only when this proxy terminates TLS).

## Retry safety

`retries` is the number of **additional attempts**, each on a different backend:

- Omitted: `min(backends - 1, 2)`.
- `0`: disabled.
- `retry_methods` defaults to `[GET, HEAD, OPTIONS]`; `[]` disables retries.

Write methods (`POST`, `PATCH`, `PUT`, `DELETE`) retry only when listed in `retry_methods` **and** the request carries exactly one non-empty `Idempotency-Key` header:

```yaml
routes:
  - path: /payments
    retries: 1
    retry_methods: [GET, HEAD, OPTIONS, POST]
    backends:
      - url: http://payments-1:9001
      - url: http://payments-2:9002
```

> [!WARNING]
> Enable write retries only when **all backends share durable, atomic deduplication** of the key. The proxy forwards the key but does not deduplicate writes itself.

Client cancellation stops retries and is not counted as a backend failure. The effective retry budget per route is shown in `/healthz`.

## HTTPS

Add a top-level `tls` section, using either certificate files:

```yaml
tls:
  cert_file: /etc/reverse-proxy/tls/fullchain.pem
  key_file: /etc/reverse-proxy/tls/privkey.pem
  https_port: 443 # default
  http_port: 80   # default
```

or automatic Let's Encrypt certificates:

```yaml
tls:
  auto_cert: true
  domains: [proxy.example.com]
  email: admin@example.com
  cache_dir: /var/lib/reverse-proxy/autocert
```

The two modes are mutually exclusive. HTTP requests are redirected to HTTPS. For `auto_cert`, DNS must point at the proxy, public ports `80` and `443` must reach it, and `cache_dir` must be persistent and writable. Keep keys and certificate caches out of version control. The management listener stays plain HTTP.

## Health and monitoring

```yaml
management:
  address: "127.0.0.1:9091"
  allowed_cidrs: ["127.0.0.0/8", "::1/128"]
```

Access is checked against the direct TCP peer only; disallowed peers get `403`. For remote monitoring, bind a private IP and allow only the monitoring subnet. These endpoints expose backend URLs.

| Endpoint | Use for | Returns `200` when |
| --- | --- | --- |
| `/livez` | Process/container liveness | The process can respond. |
| `/readyz` | Load balancer admission | Every route has a probed, healthy backend with a non-open breaker. `503` during shutdown. |
| `/healthz` | Diagnostics | All backends are healthy and no circuit is open; otherwise `503` with `"status": "degraded"`. JSON includes per-route algorithms, retries, limits, and backend state. |
| `/metrics` | Prometheus scraping | Always. |

### Metrics

Labels use configured route and backend names, not request paths. Counters reset on restart and on reload.

| Metric | Description |
| --- | --- |
| `http_requests_total{route,backend,status_code}` | Completed requests (global rate-limit rejections excluded). |
| `http_request_duration_seconds` | Request latency histogram. |
| `rate_limit_rejections_total{route}` | Rejections; `route="global"` for the global limiter. |
| `backend_attempts_total{route,backend,status_code,outcome}` | Every attempt including retries. Outcomes: `success`, `upstream_error`, `transport_error`, `timeout`, `canceled`, `response_error`. |
| `backend_attempt_duration_seconds_sum` / `_count` | Attempt duration. |
| `backend_healthy_gauge{route,backend}` | Probe health, `0` or `1`. |
| `circuit_breaker_state{route,backend,state}` | Current breaker state. |
| `circuit_breaker_trips_total{route,backend}` | Transitions to open. |

```yaml
scrape_configs:
  - job_name: reverse-proxy
    static_configs:
      - targets: ["127.0.0.1:9091"] # proxy:9091 inside Compose
```

The demo ships a [Prometheus config](prometheus/prometheus.yml) and a [Grafana dashboard](grafana/dashboards/reverse-proxy.json).

### Completion logs

Each application request writes one JSON line to stdout. Paths, queries, headers, and bodies are never logged. Diagnostics go to stderr.

```json
{"level":"INFO","msg":"request_completed","method":"GET","route":"/api","backend":"http://backend2:9002","status":200,"bytes":21,"duration_ms":1.7,"attempts":2,"outcome":"success"}
```

Requests rejected before forwarding log `attempts: 0` and `outcome: "no_attempt"`.

## Troubleshooting

- **Cannot read `config.yaml`:** pass `--config /path/to/config.yaml` or run from the directory containing it.
- **Port already in use:** stop the conflicting process or change `port` (or the Compose port mapping).
- **`502`:** the path matches no route, or the upstreams are failing. Check the proxy logs.
- **`503`:** inspect `/healthz` for unhealthy backends or open circuits, and verify the health-check path.
- **`429`:** check global and route rate limits.
- **Empty Grafana dashboard:** check `docker compose ps` and `docker compose logs proxy prometheus`, then wait for scrapes.

## Development

See [CONTRIBUTING.md](CONTRIBUTING.md) for conventions and pull request guidance.

```bash
go build .
go test ./...
go test -race ./...
go test -cover ./...
go vet ./...
```

Container smoke test (also run in CI):

```bash
docker build -t reverse-proxy-demo:local .
sh scripts/container-smoke.sh reverse-proxy-demo:local
```

See [PERFORMANCE.md](PERFORMANCE.md) for the local benchmark. Dependencies are updated by [Dependabot](.github/dependabot.yml) (Go modules, Actions) and [Renovate](.github/renovate.json) (container images).

## License

Released under the [MIT License](LICENSE).
