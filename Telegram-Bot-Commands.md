# Telegram Bot Commands

## Setup
1. Create a bot with `@BotFather` and set `TELEGRAM_MONITOR_TOKEN`.
2. Add the bot to your primary alerts group (`TELEGRAM_MONITOR_CHAT_ID`) and optionally a muted noise/audit group (`TELEGRAM_NOISE_CHAT_ID`).
3. To allow alert replies and natural-language queries in groups, disable **Group Privacy Mode** via `@BotFather` (`/setprivacy` -> `Disable`), or promote the bot to administrator.
4. Set `TELEGRAM_ALLOWED_USER_IDS` to a comma-separated list of authorized numeric Telegram user IDs.
5. Set `MONITOR_LANGUAGE=en` for English or `MONITOR_LANGUAGE=pt-BR` for Portuguese (Brazil).

## Deterministic Commands (Zero AI Calls)

| Command | Aliases | Description |
| :--- | :--- | :--- |
| `/help` | `/ajuda`, `/start` | Displays the command reference. |
| `/status` | — | Last 24h overview: container count, active rules, log levels, host status, HTTP summary, top apps, and Docker events. |
| `/errors [filter]` | `/erros [filter]` | Top error fingerprints in the last 24h filtered by `app`, `service`, or `host`. |
| `/slow [filter]` | `/lentos [filter]` | Slowest HTTP endpoints (`avg`, `max`, `reqs`, `5xx`, `4xx`). |
| `/http [filter]` | — | HTTP status class/code breakdown and top `4xx`/`5xx` endpoints. |
| `/anomalies [filter]` | `/anomalias [filter]` | Behavioral anomalies detected since last boot. |
| `/rules` | `/regras` | Active suppression (`ignore`, `snooze`) and `threshold` rules. |
| `/threshold` | — | Inspects or updates dynamic thresholds:<br>`/threshold [global\|<service> [fp:...]] <qty> <window_min> [cooldown_min]`<br>`/threshold reset global\|<service> [fp:...]` |

## Interactive AI Workflows
- **Reply to Alerts:** Reply directly to any alert (main or muted chat) with `"ignore this error"`, `"snooze for 7 days"`, `"alert if 10x in 10 min"`, or `"resume alerts"`. Scopes (`host_service`, `service`, `global`) and wildcard fingerprints (`*`) are persisted in SQLite `rules`.
- **Natural-Language Queries:** Ask free-text questions in the group (`TELEGRAM_NL_ENABLED=true`) to query the 24h SQLite snapshot.
