# Meta Model API (Muse & Llama) Reference

Status: official-source verified 2026-12-22

## Official sources

- https://dev.meta.ai/docs/models
- https://dev.meta.ai/docs/choose-a-model
- https://dev.meta.ai/docs/muse-wonder
- https://dev.meta.ai/docs/muse-ember
- https://dev.meta.ai/docs/reasoning

## Active Muse API lineup and open-weight Llama status

- Meta shut down its first-party hosted Llama API preview on 2026-07-06; `meta-llama/llama-4-maverick` and `meta-llama/llama-4-scout` are served via self-hosting or third-party inference providers (verify provider-specific context/tool limits).
- Meta Model API (`dev.meta.ai`) serves the natively multimodal Muse family (`1,048,576`-token context across text/image/video/audio/PDF -> text) over Responses, Chat Completions, and Messages endpoints:
  - `muse-wonder-1.0` (preview): frontier coding and long-horizon agents; default `reasoning.effort` is `"max"`.
  - `muse-spark-1.3` (recommended general agentic/coding; default effort `"high"`). Official docs recommend `muse-spark-1.2` when audio understanding quality is required.
  - `muse-ember-1.1` (released December 2026): low-cost high-volume subagent/tool-loop tier; default effort `"max"`, no long-context surcharge.

## Reasoning and protocol constraints

- Supported `reasoning.effort` (`reasoning_effort` on Chat Completions): `minimal`, `low`, `medium`, `high`, `xhigh`, `max` (`max` unsupported on `muse-spark-1.2`/`1.1`). `"none"` returns HTTP 400 on all Muse models.
- `logprobs: true` returns HTTP 400 on Muse Spark. Use `reasoning.summary` (`"auto"`, `"concise"`, `"detailed"`); `generate_summary` is deprecated.
- For stateless multi-turn Responses requests, pass `include: ["reasoning.encrypted_content"]` and replay returned encrypted reasoning items unchanged.

## Prompt boundary

Muse and Llama 4 models use the model-neutral Core for natural-language Prompt design. Keep reasoning effort, encrypted-reasoning replay, and endpoint-specific flags in API configuration.
