# Zhipu GLM API Reference

Status: official-source verified 2026-12-22

## Official sources

- https://docs.bigmodel.cn/cn/update/new-releases
- https://docs.bigmodel.cn/cn/guide/start/model-overview
- https://docs.bigmodel.cn/cn/guide/models/glm-5.4
- https://docs.bigmodel.cn/cn/guide/models/text/glm-5.3
- https://docs.bigmodel.cn/cn/guide/models/vlm/glm-5.3-flash
- https://docs.bigmodel.cn/cn/guide/models/text/glm-5.2
- https://docs.bigmodel.cn/cn/guide/models/text/glm-5
- https://docs.bigmodel.cn/cn/guide/capabilities/thinking
- https://docs.bigmodel.cn/cn/guide/capabilities/cache
- https://docs.bigmodel.cn/cn/guide/start/migrate-to-glm-new
- https://docs.z.ai/guides/llm/glm-5.4

## Version-sensitive limits

- GLM-5 official material documents a 200K context window; do not apply 5.2+ limits or `reasoning_effort` parameters to GLM-5 / 5.1 without verifying the exact version.
- GLM-5.2 (`glm-5.2`) and GLM-5.3 (`glm-5.3`, text-only) document 1M context and 128K max output; `glm-5.3-flash` / `glm-5.3-flashx` add native multimodal (video/image/text/file) support at 1M context and 128K max output.
- GLM-5.4 (`glm-5.4`, Loop Transformer native multimodal: video/image/text/file) is live on both the standalone BigModel / Z.ai API (since 2026-12-02) and Coding Plan, documenting 1M context and 128K max output.

## Thinking and sampling

- `glm-5.4`, `glm-5.3`, and `glm-5.3-flash` enforce thinking (`thinking.type: "enabled"` only; `"disabled"` returns an error). `glm-5.2` still permits disabling thinking (`none`/`minimal` mapped to no thinking, `low`/`medium` to `high`, `xhigh` to `max`).
- `reasoning_effort` differs by surface on 5.3/5.4: the standalone API accepts only `low`, `high`, `max` (default and recommended `max`; other values error), whereas Coding Plan remaps `none`/`minimal`/`low` -> `low`, `medium`/`high` -> `high`, and `xhigh`/`max` -> `max`.
- Official `glm-5.4` guidance recommends `temperature: 1`, `top_p: 0.95`, `thinking.clear_thinking: false` (and `stream: true` + `tool_stream: true` when streaming), and notes `glm-5.4` can occasionally enter long "marathon thinking" loops on open-ended problems.

## Tool-loop state and prompt boundary

Interleaved reasoning content and tool results must be preserved and replayed according to the target API protocol (`thinking.clear_thinking: false`). Keep stable instructions and reference specs at the front of the system prompt for prefix caching, and keep all thinking/effort/state parameters in API configuration rather than natural-language prompt text.
