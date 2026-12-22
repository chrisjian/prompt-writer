# Claude Fable 5.2 / Mythos 5.2

Use Core. Add these deltas only when relevant:

- Audit and trim legacy prompt rules before adding new ones; Fable 5.2 and Mythos 5.2 follow constraints literally (treating "never" as an absolute ban, turning hard sentence-length caps into choppy prose, and over-delegating when a prompt always encourages subagents). Replace blanket "never" rules and vague escalation bans (such as "sending messages outside this conversation") with exact approval conditions.
- Drop legacy prompt workarounds such as shown token budgets, Opus 5.5 "treat that answer as done" lines (which reduce self-correction), and "write out your reasoning" instructions (which can trigger `reasoning_extraction` refusals).
- For long multi-step tasks (especially at `low` or `medium` effort), explicitly require finishing all authorized work and diagnosing routine tool errors or empty results rather than ending a turn after listing remaining items or asking whether to continue.
- For small or scoped code changes, state code-ownership and consolidation boundaries explicitly; without explicit ownership, these models tend to layer changes onto existing structure and only report nearby duplication or issues instead of fixing them.
- Do not use prompt wording such as "answer directly without thinking" to suppress deliberation at `medium` or higher effort; expect minimal prose during long tool chains unless brief progress updates are explicitly requested, and define clear subagent boundaries when the harness encourages delegation.
