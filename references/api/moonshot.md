# Moonshot Kimi API Reference

Status: official-source verified 2026-12-22

## Official sources

- https://platform.moonshot.ai/docs/models
- https://platform.moonshot.ai/docs/api/models-overview
- https://platform.moonshot.ai/docs/guide/kimi-k3-1-pro-quickstart
- https://platform.moonshot.ai/docs/guide/kimi-k3-quickstart
- https://platform.moonshot.ai/docs/guide/use-reasoning-effort
- https://platform.moonshot.ai/docs/guide/migrating-from-openai-to-kimi
- https://platform.moonshot.cn/docs/pricing/chat

## Kimi K3.1 / K3 models

- Active flagship IDs: `kimi-k3.1-pro` (multimodal visual + text), `kimi-k3.1-pro-highspeed`, and `kimi-k3`, all offering a 1M context window.
- Earlier K2 series models (`kimi-k2.7-code`, `kimi-k2.6`, 256K context) closed to newly registered accounts starting 2026-10-31.

## Thinking, sampling, and multi-turn state

- Thinking and Preserved Thinking are always on for `kimi-k3.1-pro`, `kimi-k3.1-pro-highspeed`, and `kimi-k3`; passing a `thinking` toggle parameter is unsupported on the K3 series.
- Tune reasoning depth with `reasoning_effort`: `low`, `high`, `max`. Set `max_tokens >= 16000` so combined `reasoning_content` and visible `content` are not truncated.
- `temperature` is fixed at `1.0` on `kimi-k3.1-pro` and `kimi-k3` (other values are rejected); omit `temperature` when migrating OpenAI requests (`top_p=0.95`, `n=1`, `presence_penalty=0`). Preserve assistant `reasoning_content` across multi-turn tool loops.

## Prompt boundary

Kimi K3.1 and K3 use the model-neutral Core for natural-language Prompt design. Fixed `temperature`, always-on thinking, `reasoning_effort`, and `reasoning_content` preservation are API/protocol constraints.
