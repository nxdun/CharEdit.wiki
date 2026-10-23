# Technical Documentation & Wiki

Production-grade Rust backend API featuring a layered domain architecture, multi-stage security middleware, Prometheus/Grafana observability, and automated DigitalOcean/Cloudflare Terraform provisioning.

---

## 1. System Architecture

The application enforces strict separation between HTTP transport, payload validation, domain logic, and persistence:

```text
Request ──► Middleware (CORS, Rate Limit, Captcha, API Key, Metrics)
              │
              ▼
           Routes (/api/v1/*, /health, /validate, /metrics)
              │
              ▼
         Extractors (json_validator)
              │
              ▼
         Controllers (HTTP transport & status code mapping)
              │
              ▼
          Services (Domain logic: Contributions, YT-DLP)
              │
              ▼
         Data Layer (PostgreSQL, Redis, External APIs)
```

### Source Directory Map (`src/`)

| Module / Path | Responsibility |
| :--- | :--- |
| `main.rs` / `lib.rs` | Binary entry point, server bootstrap, and library root exports. |
| `app.rs` / `state.rs` | Router construction, middleware layering, and shared `AppState` (DB pools, config). |
| `config.rs` | Environment variable parsing and validation (verified via `src/bin/config_exit.rs`). |
| `error.rs` | Centralized error definitions and standardized JSON error responses. |
| `telemetry.rs` | Structured tracing initialization and Prometheus metrics recorder. |
| `db/postgres.rs` | PostgreSQL connection pool initialization and health verification. |
| `db/redis.rs` | Redis client/pool management for caching, queues, and rate limiting. |
| `extractors/json_validator.rs` | Custom Axum extractor for deserializing and validating JSON payloads. |

---

## 2. Security & Middleware Pipeline (`src/middleware/`)

| Middleware | File | Function |
| :--- | :--- | :--- |
| **API Key Auth** | `api_key.rs` | Validates client API keys on protected endpoints. |
| **CAPTCHA** | `captcha.rs` | Verifies client CAPTCHA tokens prior to expensive operations. |
| **Rate Limiter** | `rate_limit.rs` | Throttles client requests to prevent abuse and resource exhaustion. |
| **CORS** | `cors.rs` | Enforces allowed origins, headers, and HTTP methods. |
| **Metrics** | `metrics.rs` | Records per-route request counts, status codes, and latency histograms. |

---

## 3. API Endpoints & Domain Services

Postman request definitions and environment configurations (`Nadzu Local`, `dev`, `nadzu prod`) are located in `postman/`.

### Core & System Endpoints
* **`GET /`** (`root_controller.rs`) — Returns service status and root API metadata.
* **`GET /health`** (`health_controller.rs`) — Readiness probe checking PostgreSQL and Redis connectivity.
* **`GET /metrics`** (`telemetry.rs`) — Exposes Prometheus scrape metrics.
* **`POST /validate`** (`validation_controller.rs`) — Validates user payloads against domain rules.

### GitHub Contributions (`/api/v1/contributions`)
Managed by `contributions_controller.rs` and `services/contributions.rs`.
* **Default User:** Fetches and caches contribution history for the configured default GitHub user.
* **Specific User:** Fetches contribution activity for a specified GitHub username.

### YT-DLP Media Extraction (`/api/v1/ytdlp`)
Managed by `ytdlp_controller.rs` and `services/ytdlp/mod.rs`.
* **Supported Sites:** Lists supported media extractors.
* **Enqueue Job:** Submits a media URL to the asynchronous extraction queue.
* **List Jobs / Get Job By ID:** Retrieves metadata and execution state for queued or completed jobs.
* **Stream Job Progress:** Streams real-time job progress updates.
* **Download File:** Streams or serves the extracted media artifact.

---

## 4. Infrastructure, Observability & Operations

### Containerization & Reverse Proxy
* **Docker:** Production multi-stage build (`Dockerfile`, `docker-compose.yml`) and hot-reload development stack (`Dockerfile.dev`, `docker-compose.dev.yml`).
* **Caddy:** Reverse proxy and automatic TLS (`Caddyfile`, `Caddyfile.local`) with custom file browser UI (`infra/common/browse.html`).

### Observability (`infra/common/`)
* **Prometheus (`prometheus.yml`):** Scrapes application metrics.
* **Grafana (`grafana/provisioning/`):** Pre-configured with Prometheus datasource and three dashboards:
  * `api-health.json` — HTTP throughput, error rates, and latency percentiles.
  * `domain-services.json` — YT-DLP job metrics and GitHub contributions service telemetry.
  * `security-overview.json` — Rate limit hits, CAPTCHA rejections, and auth failures.

### Cloud Provisioning (`infra/digitalocean/`)
Terraform modules (`components/` & `accounts/naduns-team/`) manage:
* **Compute & Storage:** DigitalOcean Droplet (`r-digitalocean_droplet.tf`), `cloud-init.template` bootstrap, and attached block storage (`r-digitalocean_volume.tf`).
* **Network & DNS:** DigitalOcean Cloud Firewall (`c-digitalocean-firewall.tf`) and Cloudflare DNS zone/records (`c-cloudflare-zone.tf`, `c-cloudflare-record.tf`).

---

## 5. Development, Testing & CI/CD

### Local Quickstart
```bash
# 1. Initialize environment configuration
cp .env.example .env

# 2. Verify environment configuration
cargo run --bin config_exit

# 3. Start local development stack
docker compose -f docker-compose.dev.yml up --build

# 4. Run full test suite
cargo test
```

### Automated Testing (`tests/`)
* **Unit Tests:** `tests/layer_unit_tests.rs`
* **Integration Suite (`tests/api/`):** `auth_tests.rs`, `captcha_tests.rs`, `contributions_tests.rs`, `cors_tests.rs`, `health_tests.rs`, `rate_limit_tests.rs`, `root_tests.rs`, `routing_tests.rs`, `validation_tests.rs`, `ytdlp_tests.rs`.

### CI/CD Workflows (`.github/workflows/`)
* **`ci.yml`:** Executes formatting checks (`rustfmt.toml`), linting, and test suites on push/PR.
* **`publish-ghcr.yml`:** Builds and pushes production container images to GitHub Container Registry (GHCR).