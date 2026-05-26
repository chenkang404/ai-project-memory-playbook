# Repository Guidelines

## Startup Workflow

- Read `AGENTS.md` first.
- Then read `project_context/conventions.md`.
- Then read `project_context/codex_sessions.md` if it exists.
- Then read `project_context/topics_index.md`.

## Codex Session Registry

- At the start of a new Codex session in this repository, check `project_context/codex_sessions.md` if it exists.
- If prior sessions are recorded, show a concise list of recent or active sessions before starting other work.
- Include session ID, date, topic, status, one-line summary, and related files when available.
- Do not assume which session the user wants to resume.
- Ask whether the user wants to open one of the listed sessions or continue in the current session.

## Collaboration Rules

- Treat `project_context/` as the durable collaboration memory layer for this repository.
- Track important Codex sessions in `project_context/codex_sessions.md` so future sessions can show prior work without fuzzy history search.
- Keep dated work traces in `project_context/session_notes.md`.
- Keep reusable multi-turn conclusions in `project_context/topics/`.
- Maintain discoverability through `project_context/topics_index.md`.
- When a multi-turn discussion produces a reusable principle, decision rule, evaluation framework, or non-obvious tradeoff, ask whether it should be saved as a topic note.
- If the user agrees, create or update the topic, update the index, and leave a short dated trace in `session_notes.md`.
