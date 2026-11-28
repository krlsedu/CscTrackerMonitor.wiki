# Architecture

## High-Level Data Flow

```mermaid
flowchart LR
    DS["/var/run/docker.sock:ro<br/>+ Remote Hosts (tcp://...)"] --> DW["MultiHostDockerWatcher"]
    DW --> P["3-Layer Parser + DLP"]
    P --> DB["SQLite WAL (Batch Flush)"]
    P --> PM["Prometheus /metrics (gzip)"]
    P --> AE["AlertEngine (Rules + Anti-Storm)"]
    DB --> AD["AnomalyDetector (14d p99 + 5x)"]
    AD --> AE
    AE --> AI["Pluggable AIProvider"]
    AE --> TG["Telegram Bot"]
    DB --> HTTP["Waitress HTTP API (/health, /stats, /metrics)"]
```

## Core Components

### 1. Entrypoint & HTTP Server (`app.py`)
- Initializes `Starter(save_request=False)` from `csctracker-py-core==26.48.4`, delegating Flask, Waitress WSGI, JSON logging, `GracefulShutdown`, and the base `/metrics` route via `prometheus_client.REGISTRY`.
- Automatically compresses `/metrics` responses `>= 512` bytes with `gzip` when `Accept-Encoding: gzip` is sent.
- Exposes `GET /health` and `GET /stats` (which calls `storage.flush()` before reading SQLite WAL so callers always receive up-to-date numbers).

### 2. Multi-Host Docker Watcher (`monitor/docker_watcher.py`)
- `MultiHostDockerWatcher` spawns one `DockerWatcher` per configured host (local `DOCKER_SOCKET_URL` plus each entry in `MONITOR_REMOTE_HOSTS`).
- Self-excludes the monitor container (`detect_self_container_ids()` + container name `csctracker-monitor`) and respects `logmonitor.enabled=false` (`MONITOR_OPT_OUT_LABEL`) and `MONITOR_EXCLUDE_CONTAINERS`.
- Tracks host connectivity and emits `host_offline` (`CRITICAL`, after `MONITOR_HOST_OFFLINE_MINUTES`) and `host_recovered` (`INFO`), updating `monitor_host_up`.

### 3. SQLite WAL Batch Persistence (`monitor/storage.py`)
- **Zero line-by-line writes:** Log buckets, HTTP endpoint stats, error fingerprints, Docker lifecycle events, and `last_ts_ns` checkpoints accumulate in RAM and flush in a single SQLite WAL transaction every `MONITOR_FLUSH_INTERVAL_SECONDS` (default `30s`), on `/stats` queries, and during graceful shutdown.
- **Tables:** `rules`, `container_checkpoints`, `error_fingerprints`, `log_stats_buckets`, `http_endpoint_stats`, and `docker_events`.

### 4. Resilient Restart Backfill Without Alert Storms
- On startup, `DockerWatcher` resumes container streams from `container_checkpoints.last_ts_ns` (bounded by `MONITOR_MAX_BACKFILL_HOURS`).
- Events with `ts_ns <= last_ts_ns` are discarded to prevent second-granularity duplicates from Docker's `since` parameter.
- Events between `last_ts_ns` and `boot_ts` update **SQLite statistics only** (`storage.*`). Real-time Prometheus counters and Telegram alerts are emitted strictly for `event.ts >= boot_ts`.
