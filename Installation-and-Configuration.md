# Installation and Configuration

## Quick Start (Docker Compose)

```yaml
services:
  monitor:
    image: krlsedu/csctracker-monitor:latest
    container_name: csctracker-monitor
    restart: unless-stopped
    stop_grace_period: 35s
    ports:
      - "5000:5000"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - ./data:/app/data
    environment:
      - PORT=5000
      - MONITOR_LANGUAGE=en
      - MONITOR_HOST_NAME=my-server
      - MONITOR_DB_PATH=/app/data/monitor.db
      - AI_PROVIDER=none
      - AI_ENABLED=false
      # Optional Telegram alerts:
      # - TELEGRAM_MONITOR_TOKEN=123456:ABC...
      # - TELEGRAM_MONITOR_CHAT_ID=-1001234567890
      # - TELEGRAM_NOISE_CHAT_ID=-1009876543210
      # - TELEGRAM_ALLOWED_USER_IDS=123456789
    labels:
      - "logmonitor.enabled=false"
```

## Multi-Host Docker Monitoring

Configure `MONITOR_REMOTE_HOSTS` (or `MONITOR_DOCKER_HOSTS`) using comma-separated entries:

```env
MONITOR_HOST_NAME=primary-vps
MONITOR_REMOTE_HOSTS=tcp://10.0.0.2:7007|worker-1,tcp://10.0.0.3:7007|worker-2
MONITOR_REMOTE_DOCKER_TIMEOUT=15
MONITOR_HOST_OFFLINE_MINUTES=3
```

> Always restrict remote Docker socket access to a private overlay network (Tailscale / WireGuard) or mTLS.

## Docker Container Labels

| Label | Example | Description |
| :--- | :--- | :--- |
| `logmonitor.enabled` | `logmonitor.enabled=false` | Opts out the container from log and event monitoring (key configurable via `MONITOR_OPT_OUT_LABEL`). |
| `logmonitor.anomaly` | `logmonitor.anomaly=false` | Disables behavioral anomaly checks for the container while preserving log collection and error alerts. |
| `logmonitor.watch_silence` | `logmonitor.watch_silence=true` | Enables opt-in Dead-Man's Switch sudden silence alerts for the container. |
| `logmonitor.silence_minutes` | `logmonitor.silence_minutes=30` | Overrides `ANOMALY_SILENCE_MINUTES` for that specific container. |

## Environment Variables

See [`.env.example`](https://github.com/krlsedu/CscTrackerMonitor/blob/master/.env.example) and the [README Environment Reference](https://github.com/krlsedu/CscTrackerMonitor#environment-variables) for the complete table of all environment variables supported by `monitor/config.py`.
