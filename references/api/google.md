# Google Gemini API Reference

Status: official-source verified 2026-12-22

## Official sources

- https://aistudio.google.com/docs/models
- https://aistudio.google.com/docs/deprecations
- https://aistudio.google.com/docs/thinking
- https://aistudio.google.com/docs/models/gemini-helium
- https://aistudio.google.com/docs/whats-new-gemini-helium
- https://aistudio.google.com/docs/whats-new-gemini-4-neon
- https://aistudio.google.com/docs/mid-conversation-instructions
- https://aistudio.google.com/docs/caching
- https://ai.google.dev/gemini-api/docs/models/gemini-4-carbon
- https://ai.google.dev/gemini-api/docs/models/gemini-4-hydrogen
- https://ai.google.dev/gemini-api/docs/gemini-3
- https://ai.google.dev/gemini-api/docs/troubleshooting

## Gemini 4 family and Gemini Helium

- Active models share a unified `1,048,576`-token window (input + thinking + output) with `65,536` default synchronous output and up to `1,000,000` long-decode output via `background: true`:
  - `gemini-helium` (released 2026-12-18, no `-4-` in ID; successor to Hydrogen): `thinking_level` supports `minimal`, `low`, `medium`, `high` (default), `xhigh`; automatic video processing defaults to `auto` (pass `"processing": "auto"` explicitly when `background=true`).
  - `gemini-4-neon` (paid tier) and `gemini-4-hydrogen`: `thinking_level` supports `low`, `medium`, `high` (default), `xhigh` (`minimal` is rejected).
  - `gemini-4-carbon`: frontier reasoning tier; `thinking_level` supports `low`, `medium` (default), `high` (`xhigh` is unsupported).
  - `gemini-4-live` (Live API streaming audio/voice): omit `thinking_level` or use `MINIMAL` (`thinking_budget` and `XHIGH` are unsupported).
- Deprecation: `gemini-4-argon` was deprecated on 2026-12-15 (blocked for new projects; existing projects auto-route to `gemini-4-carbon` at Carbon pricing).
- Sampling parameters (`temperature`, `top_p`, `top_k`) are silently ignored when in-range and return HTTP 400 when out-of-range on Gemini 4 / Helium (and Gemini 3.5-3.8 Flash); omit them from requests.
- Caching: Gemini 4 Neon and Gemini Helium support implicit prefix caching only (explicit `cachedContents` is unsupported; remove `cached_content`). Note the 2027-01-12 Gemini 4 paid cache-write pricing change (`cache_control={"mode": "off"}` opts out per turn).

## Thinking and sampling (Gemini 3)

- Gemini 3 uses dynamic thinking; `thinking_level` controls maximum thinking depth and current official guidance defaults it to `high`.
- Google recommends keeping Gemini 3 `temperature` at the default `1.0` (test on target workloads rather than assuming lower values are better; lowering it on Gemini 3 can cause looping or degraded complex reasoning).
- OpenAI-compatible reasoning effort mappings are compatibility-layer behavior, not cross-vendor semantic equivalence.

## Conversation state and mid-conversation instructions

- Stateful Interactions API manages history and thought state via `previous_interaction_id` (including cross-turn model pairing such as `gemini-4-neon`/`gemini-4-carbon` for planning and `gemini-helium` for execution).
- In Interactions API (`v1beta`), mid-conversation `system_input` steps append to prior `system_instruction` / `system_input` state without deleting earlier instructions; use `added_tools` and `removed_tools` on `system_input` to keep the top-level `tools` array cache-stable.
- In stateless `generateContent` multi-turn requests, preserve prior model turns and `thought_signature` unchanged (do not copy a `thought_signature` across parallel `functionCall` parts).

## Prompt boundary

Do not claim a prompt string configures `thinking_level`, sampling, thought signatures, caching mode, or tool availability. Configure these in the API/harness.
