# GPT-6.3 Astra

Use Core. Add these deltas only when relevant:

- When migrating prompts, remove broad formatting wrappers and mandatory closing sections (such as "always include a summary and next steps") one at a time; GPT-6.3 follows broad structural rules literally even on short status or targeted tasks.
- When independent technical judgment matters, explicitly authorize reconsidering user assumptions against concrete evidence and defending, investigating, or correcting conclusions when challenged rather than agreeing by default.
- For long-running tool workflows that need user-visible progress, request brief updates at natural phase boundaries and explicitly skip routine no-change status checks.
- For code-driven animation or visual generation, specify concrete motion and visual invariants, treat specific rendering stacks (such as WebGL or Blender) as examples unless mandatory, and require inspecting rendered frames when the harness provides visual inspection.
