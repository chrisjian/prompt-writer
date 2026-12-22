# Mistral API Reference

Status: official-source verified 2026-12-22

## Official sources

- https://docs.mistral.ai/models/mistral-large-4-0
- https://docs.mistral.ai/inference/conversations/reasoning
- https://docs.mistral.ai/resources/release-notes/2026-10-29-mistral-large-4-reasoning-effort-update
- https://docs.mistral.ai/inference/model-selection

## Active models

- `mistral-large-4` (`mistral-large-4-0`, `mistral-large-latest`): ~1T MoE natively multimodal flagship with a 1M context window. Earlier Magistral standalone reasoning models are deprecated.
- Additional reasoning-capable tiers include `mistral-medium-3-5` (Mistral Medium 3.5) and `mistral-small-2603` (Mistral Small 4).

## Reasoning effort and streaming protocol

- `mistral-large-4` always reasons; valid `reasoning_effort` values are strictly `low`, `medium`, and `high` (default when omitted). Passing `"none"`, `"minimal"`, `"xhigh"`, or `"max"` returns HTTP 400 on `mistral-large-4` even if shared SDK enums list them for other models.
- In streaming responses with reasoning active, `delta.content` changes type mid-stream from a structured list of `ThinkChunk` / `TextChunk` objects during reasoning and transition to a plain string during the answer phase; client parsers must handle both shapes.

## Prompt boundary

Mistral Large 4 uses the model-neutral Core for natural-language Prompt design. Reasoning effort enums and streaming chunk shapes belong in API/client code.
