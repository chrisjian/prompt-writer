# OpenAI API Reference

Status: official-source verified 2026-12-22

## Official sources

- https://developers.openai.com/api/docs/models
- https://developers.openai.com/api/docs/models/all
- https://developers.openai.com/api/docs/guides/latest-model
- https://developers.openai.com/api/docs/guides/reasoning
- https://developers.openai.com/api/docs/guides/persistent-reasoning
- https://developers.openai.com/api/docs/models/gpt-6.2-sol
- https://developers.openai.com/api/docs/models/gpt-6.2-astra
- https://developers.openai.com/api/docs/models/gpt-6.1-terra
- https://developers.openai.com/api/docs/models/gpt-6-luna
- https://developers.openai.com/api/docs/models/gpt-6-astra
- https://developers.openai.com/api/docs/deprecations

## GPT-6.3 Astra

- Model ID: `gpt-6.3-astra` (released 2026-12-11). Context window: 1,050,000 tokens; max output: 128,000 tokens.
- `reasoning.effort` in Responses API: `low`, `medium` (default), `high`, `xhigh`, `max` (`none` rejected; Chat Completions without tools accepts up to `xhigh` and rejects `max`).
- Remove `reasoning.mode: "pro"` and `service_tier: "ultrafast"` when migrating from GPT-6.2; neither is supported on `gpt-6.3-astra` (use `service_tier: "fast"` or omit).
- Persistent reasoning (beta: `background: true`, `clock` tool, `reasoning.experimental.persistent.deadline: "24h"`) is mutually exclusive with `reasoning.effort`.
- Native audio (`input_audio`) and server-executed agentic video (`video_read`, `input_video_reference`) are API/tool configurations, not prompt switches.

## GPT-6.2 and specialized SKUs

- Model IDs: `gpt-6.2-sol` (flagship general go-to) and `gpt-6.2-astra`, plus `gpt-6.2-cyber` for approved Daybreak organizations.
- `reasoning.effort` options: `low`, `medium`, `high`, `xhigh`, `max` (`none` rejected; set effort explicitly and start from `medium` when migrating). Supports `reasoning.mode: "pro"`, Fast/Ultrafast tiers, and discounted background windows (`2h` / `8h`).
- Context window: 1,050,000 tokens. Max output: 128,000 tokens. Use the Responses API for tool calling.
- On GPT-6.2 and later, reasoning items are prefix-, user-, and model-bound (`prefix_mismatch`, `end_user_mismatch`, `model_mismatch`); keep history append-only and use `configuration_update` items to change `reasoning.effort` or `text.format` mid-conversation without invalidating the prefix cache.

## GPT-6.1 Terra / Sol and GPT-6 Luna / Astra

- `gpt-6.1-terra` and `gpt-6-luna` (1.05M context, 128K max output) accept `reasoning.effort`: `none`, `low`, `medium` (default), `high`, `xhigh`, `max` (no `minimal`). Remove `temperature`, `top_p`, and `top_logprobs` whenever `reasoning.effort` is not `none`.
- Tool calling requires the Responses API on `gpt-6.1-terra`, `gpt-6.1-sol`, and `gpt-6-astra`; `gpt-6-luna` allows Chat Completions function calling only with `reasoning_effort: "none"`.
- `gpt-6.1-sol` and `gpt-6-astra` (`model=gpt-6-astra`) accept `low`, `medium` (default on 6.1 Sol), `high`, `xhigh`, `max` and reject `none` (and `minimal`). When migrating to `gpt-6-astra` from `none` or `minimal`, start with `low` and compare results; remove unsupported sampling/logprob parameters.

## GPT-5.6 family and December 2026 retirements

- `gpt-5.6` is the Sol alias; explicit family IDs include `gpt-5.6-sol`, `gpt-5.6-terra`, and `gpt-5.6-luna` (1.05M context, 128K max output; efforts `none`, `low`, `medium` default, `high`, `xhigh`, `max`). Sol, Terra, and Luna differ in capability/cost/throughput positioning rather than natural-language prompt methodology.
- Retired in December 2026: `gpt-5` (`mini`/`nano`/`pro`) and `o3` / `o3-pro` shut down on 2026-12-11; self-serve `/v1/fine_tuning` shut down on 2026-12-15 (HTTP 410).

## Migration and prompt boundary

- Protocol compatibility does not imply model-behavior equivalence. Keep model-behavior adaptations in `references/models/openai/` and reopen official model docs before producing runnable code.
- Do not copy API fields into the model-visible prompt and claim they configure reasoning, tools, structured output, caching, or context.
