---
name: xmum-application-workspace-manager
description: "Use when setting up or maintaining an XMUM graduate application workspace with AGENTS.md, application-profile.md, application-tracker.md, durable applicant facts, target lists, decisions, and next actions."
---

# XMUM Application Workspace Manager

## Purpose

Use this skill to coordinate persistent application state across the XMUM application skills. It creates and maintains a lightweight workspace built around:

- `AGENTS.md` for durable Codex working rules.
- `application-profile.md` for stable applicant facts.
- `application-tracker.md` for targets, decisions, materials, deadlines, risks, and next actions.

The workspace starts with these two application state files. Do not create separate intake, evidence, or JSON files by default. The main advisor skill can collect information from chat text, pasted notes, dragged files, screenshots, local paths, and existing drafts, then write the useful facts into profile/tracker.

## File Roles

- `AGENTS.md`: how Codex should behave in this application workspace.
- `application-profile.md`: school, major, CGPA, ranking, language, projects, research, internships, awards, referees, career goals, constraints.
- `application-tracker.md`: target programs, fit/risk, official links, application status, material status, supervisor contacts, decision log, next actions.

The profile and tracker are read-write Markdown files and should be treated as the canonical source of truth for the private application workspace. Do not create or maintain parallel JSON files by default. If a JSON export is needed for automation, generate it from the Markdown and mark it as derivative.

Do not store secrets, passport details, full IDs, private referee contact details, or sensitive personal stories unless the user explicitly asks for a private working draft.

## Setup Workflow

1. Check whether `AGENTS.md`, `application-profile.md`, and `application-tracker.md` exist in the current workspace.
2. If missing, create them from the plugin templates in `assets/templates/` when available. If templates are unavailable, create minimal Markdown files with the same section names.
3. If the user has already given facts in the current thread, merge only stable facts into `application-profile.md`.
4. Put moving items such as target status, deadlines, missing documents, and decisions into `application-tracker.md`.
5. Tell the user they can provide information by typing, pasting notes, dragging documents/screenshots, or naming local file paths.
6. Tell the user which files were created or updated and what facts remain unknown.

## Update Rules

- Latest explicit user correction beats older file content.
- Stable facts go in `application-profile.md`.
- Program choices, official links, application rounds, material status, and next actions go in `application-tracker.md`.
- Use structured Markdown headings, bullet fields, and tables so the files are easy for both humans and Codex to maintain.
- If a fact is uncertain, write `verify` or `pending`, not a guessed value.
- For external requirements, verify official pages before writing a definitive rule into the tracker.
- Preserve the user's wording for personal preferences where possible.

## Application Skill Coordination

When another XMUM skill is used:

1. Read the profile and tracker first if they exist.
2. Reconcile those files with the latest user message.
3. Do the requested work.
4. End with either a direct file update or a concise `Tracker update` block, depending on whether the user asked Codex to maintain files automatically.

## Output Format

Return:

1. Workspace status: files found, created, or missing.
2. Current known profile in 3-6 bullets.
3. Tracker changes made or proposed.
4. Missing facts that block a sharper recommendation.
5. Next 3 actions.
