# AI Topic Capture Workflow

## Status
- confirmed

## Last Updated
- `2026-04-23`

## Background
- High-value AI collaboration often happens across several rounds instead of a single prompt.
- Teams frequently lose that value because the discussion remains in chat history only.

## Key Conclusion
- AI should not wait passively for the user to ask for a summary.
- When a discussion becomes reusable, AI should prompt the user to save it as a topic note.
- The best reminder point is usually after the discussion has stabilized but before the conversation fully moves on.

## Why It Matters
- This turns conversation into reusable team knowledge.
- It reduces repeated explanation across later sessions.
- It helps repositories accumulate decision context, not just code artifacts.

## Recommended Action
- Use a topic note system with:
  - one topic per file
  - one index file for navigation
  - one session log for dated traces

## Prompting Heuristics
- Prompt when:
  - the same theme has been discussed for multiple rounds
  - the discussion now includes principles, tradeoffs, or decision rules
  - the conclusion is likely to be reused
  - the conversation is about to shift topics

## Example Prompt
- “This discussion has produced a reusable conclusion. Do you want me to save it as a topic note?”

## File Role Split
- `AGENTS.md`: repository-level collaboration rules
- `project_context/conventions.md`: workflow details
- `project_context/topics/*.md`: reusable conclusions
- `project_context/session_notes.md`: dated activity log

## Related Files
- `AGENTS.md`
- `project_context/conventions.md`
- `project_context/topics/time_sensitive_feature_design.md`
