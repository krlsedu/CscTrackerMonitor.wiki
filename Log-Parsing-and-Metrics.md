# Log Parsing and Metrics

## 3-Layer Parsing Pipeline (`monitor/parser.py`)

### Layer 1: Structured JSON Logs
When a log line contains a valid JSON object, the parser extracts:
- **Level:** `levelname`, `type`, `level`, `severity`, `lvl` (normalized to `CRITICAL`, `ERROR`, `WARNING`, `INFO`, `DEBUG`, `TRACE`).
- **Canonical `app_name`:** Prioritizes `appName` / `app_name` from JSON, falling back to Docker Compose/Swarm service labels (`com.docker.compose.service`, `com.docker.swarm.service.name`) and finally normalized container name.
- **HTTP Telemetry:** Extracts `method`, `path`, `status`, and `duration` (supporting `ns`, `us`, `ms`, `s`, `m`, `h`).
- **Optional 5xx Promotion:** Setting `HTTP_5XX_AS_ERROR=true` automatically promotes structured HTTP logs with `status >= 500` from `INFO`/`DEBUG` to `ERROR`.

### Layer 2: Text Heuristics for Third-Party Images
For non-JSON logs (Nginx, Redis, Postgres, Mosquitto, etc.):
- `stderr` is **never** automatically treated as an error; classification always inspects content.
- Valid JSON payloads with `INFO` or `status: 200` containing the substring `"error"` are **not** flagged as errors.

### Layer 3: Multiline Stacktrace Grouping
`MultilineBuffer` buffers exception continuations (`Traceback`, `at pkg.Class(`, `Caused by:`, indented lines) and flushes a single grouped error event once a new log header arrives or `MONITOR_MULTILINE_TIMEOUT_MS` (default `350ms`) expires.

## Path Normalization & Prometheus Cardinality Guard
Before recording `monitor_http_requests_total` or `monitor_http_request_duration_seconds`:
- UUIDs become `:uuid`
- Long hex IDs become `:hex`
- Numeric segments become `:id`
- Distinct normalized paths per `(host, app, service)` are capped at `MONITOR_MAX_PATH_CARDINALITY` (default `80`); any excess paths are bucketed into `/:other` to protect Prometheus from cardinality explosions.
