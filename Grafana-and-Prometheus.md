# Grafana and Prometheus

## Prometheus Scrape Configuration

```yaml
scrape_configs:
  - job_name: "csctracker-monitor"
    scrape_interval: 15s
    metrics_path: "/metrics"
    static_configs:
      - targets: ["csctracker-monitor:5000"]
```

`/metrics` supports automatic `gzip` compression (`Accept-Encoding: gzip`) for payloads `>= 512` bytes.

## Exported Metrics

| Metric | Type | Labels |
| :--- | :--- | :--- |
| `monitor_logs_total` | Counter | `host`, `app`, `service`, `container`, `level` |
| `monitor_http_requests_total` | Counter | `host`, `app`, `service`, `method`, `path`, `status`, `status_class` |
| `monitor_http_request_duration_seconds` | Histogram | `host`, `app`, `service`, `method`, `path` |
| `monitor_docker_events_total` | Counter | `host`, `app`, `service`, `container`, `event` |
| `monitor_alerts_sent_total` | Counter | `host`, `app`, `service`, `level`, `reason` |
| `monitor_anomalies_total` | Counter | `host`, `app`, `service`, `type` |
| `monitor_monitored_containers` | Gauge | `host` |
| `monitor_host_up` | Gauge | `host` |

## Importing the Grafana Dashboards

In Grafana, navigate to **Dashboards -> New -> Import**, upload the JSON for your preferred language, and select your Prometheus datasource:
- **English:** [`grafana/dashboard_csctracker_monitor_en.json`](https://github.com/krlsedu/CscTrackerMonitor/blob/master/grafana/dashboard_csctracker_monitor_en.json) (`uid: csctracker-monitor-en-v1`)
- **Portuguese (Brazil):** [`grafana/dashboard_csctracker_monitor.json`](https://github.com/krlsedu/CscTrackerMonitor/blob/master/grafana/dashboard_csctracker_monitor.json) (`uid: csctracker-monitor-v1`)

Both dashboards contain 23 panels across 5 sections (*Overview*, *Logs & Errors*, *HTTP Performance*, *Rankings*, and *Docker & Alerts*) with standardized table legends (`Last`, `Mean`, `Median`, `Min`, `Max`) and cascading `host` -> `app` -> `service` filters.
