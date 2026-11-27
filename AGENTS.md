# Project Agent Guide

Read the project harness documents relevant to the task before making changes.


## Reporting Rules

Follow the reporting workflow for work start, progress updates, and completion reports.


- `.codex/common/rules/report.md`

## Harness Updates

When the user asks to check for or apply a yume-codex update, follow `.codex/skills/update-yume-codex/SKILL.md`.

## Project Context

Read the project description when the task depends on project purpose, scope, requirements, architecture, or technical direction. For self-contained bug fixes, copy edits, styling adjustments, and refactors that preserve behavior, use the request and nearby code unless project context is needed to resolve uncertainty.

Reuse relevant context already available in the conversation. When more context is needed, locate and read the relevant sections first; read the full document only when broader context is necessary. Routine implementation work does not require updating planning documents unless the user requests it or project requirements change.


- `.codex/context/description.md`

Read the project design reference before making UI design decisions when it exists.


- `.codex/context/design-description.md`

## Common Rules

Use the shared rules for comments, reporting, and general coding conventions.


- `.codex/common/rules`
- TypeScript only: `.codex/common/rules/typescript.md`
- Version selection: `.codex/common/rules/versioning.md`
- Encoding and text integrity: `.codex/common/rules/encoding.md`
- User-facing text in projects using i18n: `.codex/common/rules/i18n.md`
- Dummy data visibility: `.codex/common/rules/dummy-data.md`
- Build progress reporting: `.codex/common/rules/build-progress.md`
- Frontend decisions: `.codex/common/rules/frontend-decisions.md`
- Responsive CSS: `.codex/common/rules/frontend/responsive-css.md`
- Calendars and date pickers: `.codex/common/rules/frontend/calendar.md`

## Stack Rules

Apply stack-specific rules when the project uses that stack.


- React: `.codex/stacks/react/react.md`
- Expo: `.codex/stacks/expo/expo.md`
- React Native: `.codex/stacks/react-native/react-native.md`

## Work Patterns

Use the shared patterns when organizing code.


- Component separation: `.codex/common/patterns/component.md`

## Design Rules

Use the shared design rules and stack-specific design rules when building UI.


- Principles: `.codex/common/design/principles.md`
- Reference: `.codex/common/design/reference.md`
- Layout: `.codex/common/design/layout.md`
- Interaction: `.codex/common/design/interaction.md`
- React: `.codex/stacks/react/design.md`
- Expo: `.codex/stacks/expo/design.md`
- React Native: `.codex/stacks/react-native/design.md`
