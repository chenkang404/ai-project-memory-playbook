---
name: project-context-bootstrap
description: Use when setting up a new repository or reorganizing an existing one so AI collaboration has durable project instructions, dated session logs, reusable topic notes, and a topic-capture workflow. Best for projects that want AGENTS.md, project_context/, topic indexing, and rules for prompting the user to save reusable multi-turn conclusions.
---

# Project Context Bootstrap

## Overview

This skill sets up a reusable collaboration memory layer for a repository. It creates or updates `AGENTS.md`, `project_context/conventions.md`, `project_context/session_notes.md`, `project_context/topics_index.md`, `project_context/codex_sessions.md`, and starter topic files so later AI conversations can inherit stable project rules, discover prior Codex sessions, and reuse stable conclusions.

## When To Use

- Use this skill when starting a new project and you want AI collaboration rules to persist across later sessions.
- Use this skill when an existing repository has useful AI discussions but no durable structure for saving them.
- Use this skill when you want AI to prompt for saving reusable multi-turn conclusions as topic notes.
- Use this skill when you want new Codex sessions to show previously recorded sessions before starting work.

## Workflow

1. Inspect the repository before creating anything.
2. If collaboration files already exist, merge with them instead of overwriting them blindly.
3. Create or update the minimum durable structure:
   - `AGENTS.md`
   - `project_context/conventions.md`
   - `project_context/session_notes.md`
   - `project_context/topics_index.md`
   - `project_context/codex_sessions.md`
   - `project_context/topics/`
4. Add a session-registry startup rule so AI knows to show recorded Codex sessions at the beginning of a new session.
5. Add a topic-capture rule so AI knows when to prompt the user to save a reusable discussion.
6. Add at least one starter topic or template if the repository needs an example.
7. Leave a dated trace in `session_notes.md` when the framework is initialized or materially changed.

## Required Outputs

- `AGENTS.md` should explain:
  - what files to read first
  - the repository's default collaboration rules
  - that `project_context/codex_sessions.md` should be checked at startup and summarized if it contains prior sessions
  - that reusable multi-turn conclusions should be saved as topics
- `project_context/conventions.md` should explain:
  - where recorded Codex session metadata lives
  - when to show prior sessions to the user
  - where topics live
  - when AI should prompt the user to save one
  - what files to update after user confirmation
- `project_context/session_notes.md` should be a dated activity log.
- `project_context/codex_sessions.md` should list important prior Codex sessions with session ID, date, topic, status, summary, and related files.
- `project_context/topics_index.md` should list reusable topics and link to them.
- `project_context/topics/*.md` should keep one topic per file.

## Merge Rules

- If the repository already has an `AGENTS.md`, extend it rather than replacing unrelated instructions.
- If `project_context/` already exists, preserve prior notes and only add missing structure or missing workflow rules.
- If the user already has their own naming convention, follow it unless it weakens discoverability.
- Do not create duplicate note systems in parallel unless the user explicitly asks for both.

## Templates

- Use the files under `assets/templates/` as starting points.
- Copy or adapt them instead of rewriting the same boilerplate every time.
- If the project is public or shareable, anonymize sensitive feature names and examples before adding starter topics.

## Example User Requests

- "Set up this new repo so later AI conversations can keep project-specific context."
- "Create AGENTS.md and a topic note workflow for this project."
- "Bootstrap a reusable AI collaboration memory layer in this repository."
- "Turn this repo into one where AI can save stable conclusions as topic files."

## Resources

### references/
- `references/bootstrap-checklist.md`
  Use this as the decision checklist when choosing what to create and what to merge.

### assets/
- `assets/templates/AGENTS.md`
- `assets/templates/conventions.md`
- `assets/templates/codex_sessions.md`
- `assets/templates/session_notes.md`
- `assets/templates/topics_index.md`
- `assets/templates/topic_template.md`

## Success Criteria

- A new collaborator can tell what to read first.
- A new Codex session can show important prior sessions without fuzzy history search.
- The repository has a clear split between daily logs and reusable topic knowledge.
- AI has an explicit rule for prompting the user to save reusable multi-turn conclusions.
- The structure is minimal enough to keep using, not so heavy that it gets ignored.
