# Alibaba Qwen / Model Studio API Reference

Status: official-source verified 2026-12-22

## Official sources

- https://www.alibabacloud.com/help/en/model-studio/newly-released-models
- https://www.alibabacloud.com/help/en/model-studio/qwen4-max
- https://help.aliyun.com/en/model-studio/deep-thinking
- https://www.alibabacloud.com/help/en/model-studio/cot-summary
- https://help.aliyun.com/en/model-studio/qwen-code

## Active Qwen 4 and Qwen 3.8 models

- `qwen4-max`: flagship multimodal MoE (text/image/video), 1M context window (max input 991,808 non-thinking / 983,616 thinking), max output 131,072 (non-thinking) or 262,144 (thinking). `qwen4-max-preview` retired on 2026-11-25 and auto-routes to `qwen4-max`.
- `qwen4-35b-a3b` (released 2026-12-04): open-weight MoE with 1M context and hybrid thinking.
- `qwen3.8-max`, `qwen3.8-flash`, `qwen3.8-omni-flash` (hybrid thinking) and `qwen3.8-2.4t-a95b` (thinking-only) remain active alongside `qwen3.7-*` / `qwen3.6-*`. Note many SDKs/harnesses default `max_tokens` to `32768` unless explicitly raised.

## Thinking, sampling, and encrypted CoT state

- Hybrid thinking is enabled by default (`enable_thinking: true`). Native `reasoning_effort` (`reasoning.effort` in Responses) levels are `low`, `high` (default), `xhigh` (`minimal` -> `low`, `medium` -> `high`, `max` -> `xhigh`, `none` disables thinking).
- Do not pass both `reasoning_effort` and `thinking_budget` (1-262,144, default `131072`) in the same `qwen4-max` request; they are mutually exclusive.
- Official `qwen4-max` sampling defaults differ by mode: `temperature=1.0`, `top_p=0.95` in thinking mode vs `temperature=0.7`, `top_p=0.8` in non-thinking mode (`top_k=20`).
- When `preserve_thinking: true` is used with summarized thinking display across Chat/DashScope, Responses, or Anthropic-compatible endpoints, replay returned encrypted CoT fields (`encrypted_content` / `signature`) unchanged on every multi-turn and tool-call step.

## Prompt boundary

Qwen 4 and Qwen 3.8 use the model-neutral Core for natural-language Prompt design. Thinking switches, `reasoning_effort` vs `thinking_budget` exclusivity, and encrypted CoT replay belong in API configuration.
