# Claude Opus 5.6

Use Core. Add these deltas only when relevant:

- For non-coding research tasks, explicitly scope search breadth and ask to inspect only needed sections; Opus 5.6 otherwise explores broadly and increases token use. Conversely, on legal or deep research deliverables where Opus 5.6 defaults to terse synthesis, explicitly request full detail and drop legacy brevity-grammar hacks.
- Instruct the model to treat warnings and earlier interim plans as items to verify rather than hard blockers so it does not pause for unnecessary check-ins.
- For strict word or character ceilings (outside forms or in-place edits), instruct the model to aim for roughly 70% of the maximum rather than the raw limit; for math at `low` or `medium` effort, allow step-by-step derivation even when only a final number is requested.
- When list continuity, visual polish, or human effort estimates matter, ask to indent quotes and code blocks under list items, request visual refinement explicitly, and specify whether humans or AI perform the estimated work.
