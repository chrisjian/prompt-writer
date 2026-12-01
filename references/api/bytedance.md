# ByteDance / Doubao API Reference

Status: official-source verified 2026-12-01

ByteDance Seed 是模型侧品牌/组织；当前主要开发者 serving/API 平台是 Volcengine / Ark（火山引擎/火山方舟）及海外 BytePlus。目录按厂商统一使用 `bytedance`，但实际接入参数仍以 Volcengine/Ark 或 BytePlus 当前文档为准。

## Official sources

- https://developer.volcengine.com/articles/7610285824933445675
- https://developer.volcengine.com/articles/7636596381943070763
- https://developer.volcengine.com/articles/7615528054736945158
- Use the current Volcengine Ark / BytePlus model and API console documentation for runnable endpoint and model-name details.

## Integration surfaces

- Coding Plan and online inference are different integration surfaces with different Base URL / model-name / billing conventions. Do not mix their configuration.
- Seed 2.1 models include `doubao-seed-2-1-pro-260915` and `doubao-seed-2-1-lite-260915` (1M context on Volcengine Ark), plus `dola-seed-2-1-turbo-260628` on BytePlus.
- `doubao-seed-evolving` is a weekly rolling model; pin a dated snapshot ID when reproducible behavior is required.
- Seed 2.x model IDs, thinking/reasoning controls and supported capabilities can change by variant/version; verify the exact current model before returning runnable code.
- Multimodal, GUI and Computer Use/tool capabilities are also variant- and host-dependent.

## Coding Plan

The Code variant is positioned for coding/IDE/Skills workflows, but this does not mean every generic online inference endpoint automatically exposes the same harness tools or Coding Plan behavior.

## Migration boundary

- Seed 2.0 → Seed 2.1 / Evolving: recheck model ID, context limits, thinking/effort controls and conversation-state requirements.
- Coding Plan ↔ online inference: recheck endpoint, model name, authentication/billing surface and available tools.

## Prompt boundary

Doubao Seed 2.x and Doubao-Seed-Evolving use the model-neutral Core for natural-language Prompt design. Endpoint/model-name details, thinking controls and tool availability belong here; prompt wording does not substitute for actual configuration.
