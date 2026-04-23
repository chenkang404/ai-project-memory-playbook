# Repository Guidelines

This repository is a playbook for turning high-value AI conversations into reusable team knowledge.

## Working Rules

- Treat `project_context/` as the long-term memory layer for this repository.
- Keep daily execution traces in `project_context/session_notes.md`.
- Keep reusable multi-turn conclusions in `project_context/topics/`.
- Maintain discoverability through `project_context/topics_index.md`.
- When a multi-turn discussion produces a reusable principle, decision rule, evaluation framework, or non-obvious tradeoff, ask whether it should be saved as a topic.
- If the user agrees, create or update the topic file, update the index, and leave a short dated trace in `session_notes.md`.

## Content Rules

- Use anonymized feature names when a real business feature is sensitive.
- Preserve the underlying modeling issue even after anonymization.
- Prefer one topic per file instead of mixing many topics in a single document.
