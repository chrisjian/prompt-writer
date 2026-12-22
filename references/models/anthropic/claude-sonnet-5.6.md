# Claude Sonnet 5.6

Use Core. Add these deltas only when relevant:

- When migrating latency-sensitive tasks that previously ran with thinking disabled, you can explicitly request minimal thinking in the prompt (exempting multi-step arithmetic) because Sonnet 5.6 keeps adaptive thinking enabled.
- Bound open-ended web research depth explicitly to avoid over-searching and context bloat, and instruct the model to finish with sensible defaults rather than asking non-blocking questions or making unrequested adjacent edits.
- Audit literal formatting and tag bans: clarify that "no tags or footnotes" applies only to user-visible prose when platform citation markers are required, review inherited anti-Markdown bans (followed literally), and remove "write reasoning in the response" instructions.
- In multi-turn tool workflows where the available toolset changes, explicitly instruct the model not to call tools from earlier turns that are no longer available; when brief user visibility is needed before tool calls, ask for one short sentence ahead of the call.
