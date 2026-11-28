# Security and DLP

## Docker Socket Hardening
- Always mount the local Docker socket read-only: `/var/run/docker.sock:/var/run/docker.sock:ro`.
- For stricter isolation, put a read-only Docker socket proxy in front of `CscTrackerMonitor` allowing only `CONTAINERS`, `EVENTS`, `VERSION`, and `_PING`, and point `DOCKER_SOCKET_URL` to it.
- Never expose `MONITOR_REMOTE_HOSTS` Docker sockets to the public internet; always use a private overlay network (Tailscale / WireGuard) or mTLS.

## Telegram Authorization
- The bot ignores messages from any chat ID not listed in `TELEGRAM_MONITOR_CHAT_ID` or `TELEGRAM_NOISE_CHAT_ID`.
- Set `TELEGRAM_ALLOWED_USER_IDS` with numeric Telegram user IDs so unauthorized group members cannot trigger commands, alter rules, or run NL queries.

## Built-In DLP Sanitization (`monitor/parser.py`)
`sanitize_sensitive_data()` runs before storing samples in SQLite, sending Telegram messages, or dispatching snippets to an `AIProvider`, masking:
- URLs with embedded credentials (`scheme://user:pass@host`)
- Telegram bot token URLs (`https://api.telegram.org/bot<TOKEN>`)
- `Authorization` headers (`Bearer`, `Basic`, `Token`) and standalone `Bearer` tokens
- Google API keys (`AIza...`), OpenAI/Stripe keys (`sk-...`), GitHub tokens (`ghp_...`, `github_pat_...`), Tailscale keys (`tskey-...`), PyPI tokens (`pypi-...`), Slack tokens (`xox...`), and JWTs (`eyJ...`)
- Key/value secrets matching `password`, `passwd`, `pwd`, `secret`, `token`, `api_key`, `apikey`, `access_token`, `refresh_token`, `client_secret`, and `private_key`

## Minimal Container Image Surface
`.dockerignore` uses a strict whitelist so only `app.py`, `requirements.txt`, `app_name.txt`, `version.txt`, and `monitor/**/*.py` enter the published Docker image.
