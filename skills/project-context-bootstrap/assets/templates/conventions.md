# Conventions

## Codex Session Registry

### Purpose
- Help new Codex sessions show prior project sessions without relying on fuzzy history search.
- Let the user choose which historical session to open or whether to continue in the current session.

### Storage
- Session registry: `project_context/codex_sessions.md`

### Startup Behavior
- At the start of a new Codex session, read `project_context/codex_sessions.md` if it exists.
- If sessions are recorded, show a concise list of recent or active sessions.
- Include session ID, date, topic, status, one-line summary, and related files when available.
- Do not guess which session the user wants.
- Ask whether the user wants to open one of the listed sessions or continue in the current session.

### When To Record A Session
- The session contains important project setup or recovery context.
- The session covers a long-running task likely to continue later.
- The session produces reusable decisions, workflows, or technical conclusions.
- The user explicitly asks to preserve the session ID.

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
