# Gemini 4 / Gemini Helium

Use Core. Add these deltas only when relevant:

- Express conciseness, anti-repetition, and tone or diversity requirements directly in prompt instructions rather than relying on sampling parameters, which Gemini 4 and Gemini Helium ignore.
- Do not prompt the model in system or user text to invent raw-text JSON tool-call envelopes without declaring native tools or schemas, as ad-hoc simulated tool calls can trigger `MALFORMED_FUNCTION_CALL`.
- When issuing mid-conversation system instruction updates where earlier system instructions remain in context, explicitly name and supersede the prior conflicting rule (for example, "Ignore the earlier instruction that...") instead of stating only the new rule.
