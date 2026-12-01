# Claude Fable 5.2

Use Core. Add these deltas only when relevant:

- Audit and trim legacy prompt rules before adding new ones; Fable 5.2 follows constraints literally (treating "never" as an absolute ban, turning hard sentence-length caps into stilted prose, and over-delegating when a prompt always encourages subagents). Replace blanket "never" rules with explicit approval conditions or exceptions.
- For long multi-step tasks (especially at `low` or `medium` effort), explicitly require finishing all authorized work rather than ending a turn after listing remaining items, asking whether to continue, or hitting routine blockers such as timeouts.
- For small or scoped code changes, state code-ownership and modification boundaries explicitly; without explicit ownership, Fable 5.2 tends to layer changes onto existing structure and only report nearby issues instead of fixing them.
- Do not use prompt wording such as "answer directly without thinking" to suppress deliberation at `medium` or higher effort; control thinking depth through API effort configuration instead.
- Expect minimal prose during long tool-call chains by default; in harnesses that encourage delegation, define explicit subagent boundaries to avoid unnecessary delegation cost.
