# MiniMax API Reference

Status: official-source verified 2026-12-22

## Official sources

- https://platform.minimax.io/docs/release-notes/models
- https://platform.minimaxi.com/docs/release-notes/models
- https://platform.minimax.io/docs/guides/text-models-matrix
- https://platform.minimax.io/docs/guides/text-generation
- https://platform.minimax.io/docs/api-reference/text-openai-api
- https://platform.minimax.io/docs/api-reference/text-prompt-caching

## Active M4 and M3.1 models

- `MiniMax-M4` (released 2026-12-03) and `MiniMax-M4-Highspeed` (pay-as-you-go high-throughput tier): native multimodal (text/image/video), 1M context window, 128K default / 256K max output (optional US endpoint `api-us.minimax.io`).
- `MiniMax-M3.1-Flash`: multimodal coding model, 1M context, 128K default / 512K max output. `MiniMax-M3` (1M context) remains active and allows disabling thinking, whereas `MiniMax-M2.5` and `MiniMax-M2.7` retired on 2026-11-18.

## Thinking, sampling, and tool-loop state

- Adaptive thinking is always on and cannot be disabled on `MiniMax-M4`, `MiniMax-M4-Highspeed`, and `MiniMax-M3.1-Flash`; sending `thinking: {"type": "disabled"}` or `reasoning_effort: "none"` returns HTTP 400 (error code `2013`).
- `reasoning_effort` (OpenAI-compatible) / `output_config.effort` (Anthropic-compatible) accepts `low`, `medium`, `high`, `xhigh`, `max` (default `max`; ignored on `MiniMax-M3`). Use `max_completion_tokens` (`max_tokens` is deprecated; thinking counts toward the cap).
- Sampling is fixed at `temperature: 1` and `top_p: 0.95`.
- In multi-turn tool loops, append the complete assistant turn (`thinking`+`text`+`tool_use` or `reasoning_content`+`tool_calls`). Because `MiniMax-M4` thinks on demand, simple tool calls may omit thinking blocks — guard readers for optional presence while replaying the full response object, and order prefixes `system -> tools -> user` for caching.

## Prompt boundary

MiniMax M4 and M3.1 use the model-neutral Core for natural-language Prompt design. Keep effort, fixed sampling, token caps, and response-replay rules in API configuration.
