# Claude Haiku 5.5

Use Core. Add these deltas only when relevant:

- When search tools are available (especially with long system prompts or `low` effort), include the current date once at conversation start and nudge search for post-cutoff or fast-changing facts, while avoiding blanket "always search regardless of confidence" rules that cause excessive unnecessary searches.
- For long coding or multi-step agent prompts at `low` or `medium` effort, explicitly require completing all requested steps and running real verification checks (such as build, test, or typecheck) before finishing.
- When running with thinking disabled alongside structured JSON output and tools, explicitly state that the JSON format applies only to the final answer and that needed tools must be called first with no preceding text.
