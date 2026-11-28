# Anomaly Detection

`AnomalyDetector` (`monitor/anomaly_detector.py`) runs periodically (`ANOMALY_CHECK_INTERVAL_SECONDS=60`) over `ANOMALY_WINDOW_MINUTES=5` buckets stored in SQLite WAL.

## Baselines, Warm-up, and 5x Escalation
- **Warm-Up (`ANOMALY_WARMUP_HOURS=24`):** Baseline-relative anomalies stay silent until sufficient SQLite history exists. (`crash_loop`, `http_5xx_spike`, `silence`, and `host_offline` do not require warm-up.)
- **Hourly Baseline & 14-Day `p99` (`ANOMALY_BASELINE_DAYS=14`, `ANOMALY_PEAK_FACTOR=1.5`):** Limits are computed as `max(floor, hourly_baseline * factor, historical_p99 * peak_factor)` to prevent false positives on normal daily traffic peaks.
- **Severity Escalation (`ANOMALY_ESCALATION_FACTOR=5.0`):** `WARNING` anomalies route to `TELEGRAM_NOISE_CHAT_ID` (when configured). If a metric breaches `limit * 5.0`, it escalates to `ERROR` (`*_severe`) and routes directly to the primary `TELEGRAM_MONITOR_CHAT_ID`.

## Supported Anomaly Types

| Type | Level | Details |
| :--- | :--- | :--- |
| `log_spike` / `log_spike_severe` | `WARNING` / `ERROR` | Requires `ANOMALY_LOG_SPIKE_CONSECUTIVE=2` consecutive windows above limit. |
| `error_spike` | `ERROR` | `ERROR + CRITICAL` spike against hourly baseline, `p99`, and `ANOMALY_ERROR_FLOOR=15`. |
| `http_volume_spike` / `http_volume_spike_severe` | `WARNING` / `ERROR` | HTTP volume above `max(150, baseline * 4.0, p99 * 1.5)` for `2` consecutive windows. |
| `http_latency` / `http_latency_severe` | `WARNING` / `ERROR` | Service-wide mean latency above `max(2.0s, baseline * 3.0, p99 * 1.5)` (min `10` reqs). |
| `http_endpoint_latency` / `http_endpoint_latency_severe` | `WARNING` / `ERROR` | Isolated endpoint latency above `max(3.0s, baseline * 3.0, p99 * 1.5)` (min `5` reqs); deduplicated when service-wide alert is already active. |
| `http_5xx_spike` | `ERROR` | `>= 3` 5xx responses and `>= 5.0%` error rate in window. |
| `http_4xx_spike` / `http_4xx_spike_severe` | `WARNING` / `ERROR` | `>= 10` 4xx responses and `>= max(25%, baseline * 3.0)`. |
| `http_volume_drop` / `http_volume_drop_severe` | `WARNING` / `ERROR` | Compares against weekday vs. weekend hourly baseline (`>= 50` reqs/5m, `p05 > 0`): `<= 20%` for `3` cycles (`WARNING`) or `<= 5%` for `10` cycles (`ERROR`). |
| `crash_loop` | `CRITICAL` | `>= 3` restarts/unexpected exits within `10m`. |
| `silence` / `silence_severe` | `WARNING` / `ERROR` | Opt-in (`logmonitor.watch_silence=true` or `ANOMALY_SILENCE_SERVICES`) zero activity for `>= 15m` (`5x` triggers `severe`). |
| `host_offline` / `host_recovered` | `CRITICAL` / `INFO` | Docker host unreachable for `>= 3m` and recovery notice. |
