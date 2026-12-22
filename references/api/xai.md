# xAI API Reference

Status: official-source verified 2026-12-22

## Official sources

- https://docs.x.ai/developers/release-notes
- https://docs.x.ai/developers/grok-4-7
- https://docs.x.ai/developers/models/grok-4.7
- https://docs.x.ai/developers/model-capabilities/text/best-practices
- https://docs.x.ai/developers/model-capabilities/text/reasoning
- https://docs.grok.com/developers/advanced-api-usage/context-compaction
- https://docs.grok.com/developers/rest-api-reference/inference/responses

## Grok 4.7 and Grok 4.6 configuration

- Official developer docs and endpoints are served across `docs.x.ai` and `docs.grok.com` (`https://api.grok.com/v1`). Responses API (`POST /v1/responses`) is primary; official Best Practices mark Chat Completions as deprecated.
- `grok-4.7` (active flagship) and `grok-4.6`: 500,000-token context window (Best Practices default `max_output_tokens`: `128,000`), `reasoning.effort` levels `low`, `medium`, `high` (default), `xhigh` (reasoning cannot be disabled; `grok-4.5` silently maps `xhigh` to `high`, and only `grok-4.3` accepts `"none"`).
- Sampling: official guidance recommends `temperature: 0.7` and `top_p: 0.95`. The server caps values above a model's internal ceiling and echoes the capped sampling values in the response.
- Responses API on `grok-4.7` exposes summarized reasoning and always returns `reasoning.encrypted_content` even without `include`; replay the full output items (including encrypted reasoning) unchanged on every turn or chain via `previous_response_id`. Prefer streaming and set client timeouts >= 900s (>= 1800s for long evals).

## Current information, caching, and compaction

- Grok does not obtain realtime information merely because a prompt asks for it; enable Web Search, X Search, or custom tools in the API/harness.
- For cache affinity, use a stable per-conversation `prompt_cache_key` on Responses API (or `x-grok-conv-id` metadata where legacy Chat Completions / gRPC SDKs remain in use) and keep message prefixes append-only (dropping encrypted reasoning breaks cache hits).
- Context compaction (`POST /v1/responses/compact`) must be called while the conversation still fits within the context window; replay compacted output verbatim as the new prefix.

## Prompt boundary

Search availability, reasoning effort, sampling caps, cache keys, and compaction are API/harness settings. Grok 4.7 and Grok 4.6 use the model-neutral Core for natural-language prompts.
