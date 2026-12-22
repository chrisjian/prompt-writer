# ByteDance / Doubao API Reference

Status: official-source verified 2026-12-22

ByteDance Seed 是模型侧品牌/组织；当前主要开发者 serving/API 平台是国内 Volcengine / Ark（火山引擎/火山方舟）与海外 BytePlus ModelArk。目录按厂商统一使用 `bytedance`，实际接入参数以对应平台当前文档为准。

## Official sources

- https://seed.bytedance.com/
- https://ark.volcengine.com/region:cn-beijing/model/detail?name=doubao-seed-evolving
- https://docs.byteplus.com/en/docs/modelark/model-list
- https://docs.byteplus.com/en/docs/modelark/model-parameter-support
- https://docs.byteplus.com/en/docs/modelark/deep-thinking
- https://developer.volcengine.com/articles/7610285824933445675
- https://developer.volcengine.com/articles/7636596381943070763

## Integration surfaces and active models

- Coding Plan and online inference are distinct integration surfaces with different Base URL, model-name, tool, and billing conventions (e.g., Seed 2.0 Code / Coding Plan vs generic Ark online inference endpoints). Do not mix their configurations or assume a Code variant automatically exposes IDE harness tools on online inference.
- Volcengine Ark (CN) active models include `doubao-seed-evolving` (weekly rolling Coding & GUI/Agent flagship: 1,024K context, 256K max output / 256K max thinking; pin a dated snapshot when reproducibility is required), `doubao-seed-2-1-pro-260915`, and `doubao-seed-2-1-lite-260915` (~1M context).
- BytePlus ModelArk (Global) serves `dola-seed-2-1-turbo-260628` (**256K context**, max output includes CoT; `thinking.type`: `enabled` default or `disabled`; `reasoning_effort`: `minimal`, `low`, `medium`, `high` default across Chat Completions and Responses API) alongside `seed-2-0-*` variants. Note that managed agent endpoints can lock `reasoning_effort` (e.g., `high` only).

## Migration and prompt boundary

- When migrating across Seed 2.0 -> Seed 2.1 / Evolving, or between Volcengine Ark, BytePlus ModelArk, and Coding Plan, recheck exact model IDs, platform-specific context limits (1M on Ark vs 256K on BytePlus Turbo), and supported `thinking` / `reasoning_effort` values.
- Doubao Seed 2.x and `doubao-seed-evolving` use the model-neutral Core for natural-language Prompt design.
