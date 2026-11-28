# CscTrackerMonitor Wiki

Welcome to the official **CscTrackerMonitor** documentation!

**CscTrackerMonitor** is a lightweight, zero-coupling observability service for single- or multi-host Docker environments. It streams container logs and lifecycle events through a read-only `docker.sock`, persists aggregated metrics and behavioral baselines in SQLite WAL, exposes Prometheus `/metrics` (with automatic gzip compression), detects behavioral anomalies, and ships a bilingual (`en` / `pt-BR`) interactive Telegram bot with pluggable AI triage.

## Documentation Map

1. **[Architecture](Architecture)** — Multi-host streaming, 3-layer parser, SQLite WAL batch flushing, `last_ts_ns` backfill, and Waitress HTTP endpoints.
2. **[Installation and Configuration](Installation-and-Configuration)** — Docker Compose setup, multi-host configuration, Docker container labels, and full environment variable reference.
3. **[Log Parsing and Metrics](Log-Parsing-and-Metrics)** — JSON & heuristic log parsing, multiline stacktrace grouping, HTTP `2xx`–`5xx` extraction, `HTTP_5XX_AS_ERROR`, path normalization, and cardinality caps.
4. **[Anomaly Detection](Anomaly-Detection)** — All 17 anomaly types (`log_spike`, `error_spike`, `http_volume_spike`, `http_latency`, `http_endpoint_latency`, `http_5xx_spike`, `http_4xx_spike`, `http_volume_drop`, `crash_loop`, `silence`, `host_offline`/`host_recovered`), 24h warm-up, 14d `p99` baseline, and `5x` escalation.
5. **[Telegram Bot Commands](Telegram-Bot-Commands)** — Bot setup, Group Privacy Mode, bilingual commands, dynamic `/threshold`, alert reply rules, and natural-language Q&A.
6. **[AI Providers](AI-Providers)** — Pluggable `AIProvider` interface (`none` | `csctracker`), anti-loop guard, and step-by-step guide to build custom providers.
7. **[Grafana and Prometheus](Grafana-and-Prometheus)** — Prometheus scrape config, exported metrics reference, and bilingual Grafana dashboards (`en` and `pt-BR`).
8. **[Security and DLP](Security-and-DLP)** — Read-only `docker.sock` hardening, private remote Docker hosts, Telegram user allowlist, and built-in DLP redaction.
