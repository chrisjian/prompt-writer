# DeepSeek API Reference

Status: official-source verified 2026-12-22

## Official sources

- https://api-docs.deepseek.com/news/news261214/
- https://api-docs.deepseek.com/updates/
- https://api-docs.deepseek.com/quick_start/pricing/
- https://api-docs.deepseek.com/guides/thinking_mode/
- https://api-docs.deepseek.com/guides/responses_api/
- https://api-docs.deepseek.com/guides/anthropic_api/
- https://api-docs.deepseek.com/guides/tool_calls/
- https://api-docs.deepseek.com/guides/computer_use/
- https://api-docs.deepseek.com/guides/web_tools/

## V4 / V4.1 models, thinking, and sampling

- Active IDs:
  - `deepseek-flash`: serves `DeepSeek-V4.1-Flash-1214` (upgraded 2026-12-14 over `1017`; multimodal text+image input, 1M context, 384K max output, parallel tool calls, deferred tool loading `defer_loading`, and long-horizon Computer Use).
  - `deepseek-v4-pro`: text-only flagship (1M context, 384K max output; ignores `defer_loading` and is not recommended for Computer Use).
- Thinking is enabled by default with default effort `high`. Native effort levels are `low`, `high`, `max`; compatibility inputs such as `medium` and `xhigh` map to `high`. Disable thinking via `reasoning: {"effort": "none"}` (Responses API) or `thinking: {"type": "disabled"}` (Anthropic-compatible API).
- Sampling in thinking mode: on `deepseek-v4-pro`, `temperature`, `top_p`, `presence_penalty`, and `frequency_penalty` do not affect generation in thinking mode; on `deepseek-flash` (`V4.1-Flash-1214`), `temperature` and penalties remain no-ops in thinking mode while `top_p` takes effect in thinking mode (lower bound `0.95`) and is fixed at `1.0` in non-thinking mode.

## Tool-loop state and interfaces

- With thinking + tools across Chat, Responses, and Anthropic-compatible interfaces, historical `reasoning_content` / thinking blocks must be preserved and returned unchanged on subsequent tool-loop turns; missing state can cause HTTP 400 errors.
- Mid-conversation system messages follow `in-history` override semantics (later system messages override conflicting earlier ones) and must not be inserted between a tool call and its tool result.
- Built-in web tools (`deepseek_web_search`, `deepseek_read_url`) cannot be forced in `tool_choice` (returns 400), and `web_fetch_tool_result` encrypted `signature` payloads must be replayed unchanged. Strict function schemas require `https://api.deepseek.com/beta` with `strict: true`, all properties `required`, and `additionalProperties: false`.

## Migration and prompt boundary

When migrating earlier `deepseek-chat`, `deepseek-reasoner`, or `V4.1-Flash-1017` integrations, recheck model IDs, modal capabilities, `top_p` behavior, and preserved `reasoning_content` state. Keep task instructions in Core and protocol state in API configuration.
