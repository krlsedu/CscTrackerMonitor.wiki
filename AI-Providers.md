# AI Providers

AI integration is abstracted behind `AIProvider` in [`monitor/ai_provider.py`](https://github.com/krlsedu/CscTrackerMonitor/blob/master/monitor/ai_provider.py).

## Built-In Providers
- **`none` (`NullAIProvider`):** Standalone mode with zero external AI calls. Deterministic commands (`/status`, `/errors`, `/slow`, `/http`, `/anomalies`, `/rules`, `/threshold`) and all metrics/anomaly detectors continue operating normally.
- **`csctracker` (`CscTrackerAIProvider`):** Calls `AI_URL` (default `http://ai-processor:5000/analyze`) with optional Bearer `TOKEN_CSCTRACKER`, switching prompts automatically between `en` and `pt-BR` based on `MONITOR_LANGUAGE`.

## Anti-Loop Protection
`AlertEngine.is_ai_allowed_for_app` automatically skips AI triage calls for logs originating from AI gateways (`CscTrackerIA`, `CscTrackerAI`, `CscTrackerAiCore`, `AiProcessor`) and `CscTrackerMonitor` itself, preventing feedback loops if the AI service logs an outage.

## Adding a Custom Provider (e.g., Gemini, OpenAI, Ollama)
1. Subclass `AIProvider` and implement:
   - `triage_error(app_name, level, sanitized_text) -> Optional[str]`
   - `parse_rule_command(alert_text, user_reply) -> Optional[dict]` (validated via `validate_rule_payload`)
   - `answer_stats_question(question, stats_snapshot) -> Optional[str]`
   - `analyze_anomaly(app_name, service_name, anomaly_type, summary_text) -> Optional[str]`
2. Add any required environment variables to `MonitorConfig` (`monitor/config.py`) and `.env.example`.
3. Register the provider name in `build_ai_provider(config)`.
4. Add offline mocked unit tests in `tests/`.
