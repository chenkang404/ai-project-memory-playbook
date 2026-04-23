# Conventions

## Topic Capture Workflow

### Purpose
- Capture reusable conclusions from multi-turn AI discussions.
- Make important reasoning discoverable in later sessions.

### Storage
- Topic index: `project_context/topics_index.md`
- Topic files: `project_context/topics/<topic_name>.md`
- Daily trace: `project_context/session_notes.md`

### When To Prompt For Saving
- The same topic has been discussed for multiple rounds.
- The discussion has moved beyond surface Q&A into mechanism, tradeoff, or boundary clarification.
- A stable conclusion, framework, or decision rule has emerged.
- The conversation is about to change topics.

### What To Save
- Reusable modeling principles
- Non-obvious tradeoffs
- Operational decision rules
- Evaluation frameworks
- Collaboration patterns that should persist across later sessions

### What To Do After Confirmation
1. Create or update a single-topic file in `project_context/topics/`.
2. Update `project_context/topics_index.md`.
3. Add a short dated trace in `project_context/session_notes.md`.

## Topic File Structure

- `Status`
- `Last Updated`
- `Background`
- `Key Conclusion`
- `Why It Matters`
- `Recommended Action`
- `Evaluation Guidance`
- `Related Files`

## Modeling Note For Time-Sensitive Features

When a feature increases naturally over time, do not ask only whether it is predictive.

Also ask:

- Does it reflect real lifecycle change?
- Or does it create threshold drift because samples age across split points?

Preferred mitigations:

- bucket the feature
- cap the feature
- convert it into lifecycle labels
- add normalized behavior features
- evaluate with time-based validation
