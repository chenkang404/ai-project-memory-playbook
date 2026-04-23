# Conventions

## Topic Capture Workflow

### Purpose
- Capture reusable conclusions from multi-turn AI discussions.
- Keep important reasoning discoverable in later sessions.

### Storage
- Topic index: `project_context/topics_index.md`
- Topic files: `project_context/topics/<topic_name>.md`
- Daily trace: `project_context/session_notes.md`

### When To Prompt For Saving
- The same topic has been discussed for multiple rounds.
- The discussion has moved into mechanism, tradeoff, or boundary clarification.
- A stable conclusion or framework has emerged.
- The conversation is about to change topics.

### What To Do After Confirmation
1. Create or update a single-topic file in `project_context/topics/`.
2. Update `project_context/topics_index.md`.
3. Add a short dated trace in `project_context/session_notes.md`.
