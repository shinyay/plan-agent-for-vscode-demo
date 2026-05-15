---
title: "Todo App — User Stories"
slug: todo-app
type: user-stories
language: en
status: final
created: 2026-05-14
updated: 2026-05-14
---

# User stories: Todo App

## Summary

Five P0 stories cover the critical capture / list / complete / search loop. Three P1 stories add tagging.

## Stories

### US-001: Capture a task quickly

- **As a** solo developer in the middle of work
- **I want** to record a task in under 3 seconds
- **So that** I don't lose context switching to my todo tool
- **Priority:** P0
- **Acceptance criteria:**
  - Given a cold-loaded app, when I press the capture shortcut and type a title and Enter, then the task is persisted within 3 seconds (P95).
  - Given the capture input is focused, when I press Escape, then the input clears without saving.

### US-002: Mark a task complete

- **As a** user finishing a task
- **I want** to click a checkbox to mark it done
- **So that** my open list shrinks
- **Priority:** P0
- **Acceptance criteria:**
  - Given an open task in the list, when I click its checkbox, then it is marked complete and disappears from the open view within 100 ms.
  - Given a completed task, when I click its checkbox again, then it returns to open.

### US-003: View today's open tasks

- **As a** user with a list of open tasks
- **I want** to see them ordered by most-recent first
- **So that** my latest captures are at the top
- **Priority:** P0
- **Acceptance criteria:**
  - Given multiple open tasks, when I open the app, then they render newest-first within 100 ms.
  - Given more than 100 open tasks, when I scroll, then rendering remains smooth (60 fps).

### US-004: Search tasks

- **As a** user looking for an old task
- **I want** to type a substring and see matches
- **So that** I can find tasks without scrolling
- **Priority:** P0
- **Acceptance criteria:**
  - Given a search input, when I type 3+ characters, then matching tasks (open + archived) appear within 100 ms.
  - Given the search has matches, when I clear the input, then the full open list returns.

### US-005: Archive completed tasks

- **As a** user keeping the list tidy
- **I want** to bulk-archive completed tasks
- **So that** my open view stays focused
- **Priority:** P0
- **Acceptance criteria:**
  - Given completed tasks exist, when I click "Archive done", then they leave the open view but remain searchable.
  - Given archived tasks, when I open the archive view, then they appear newest-first.

### US-006: Tag a task

- **As a** user organizing related tasks
- **I want** to attach free-form tags
- **So that** I can filter by topic
- **Priority:** P1
- **Acceptance criteria:**
  - Given a task, when I add a tag string, then it appears alongside the task and is searchable.

### US-007: Filter by tag

- **As a** user looking at tasks for one project
- **I want** to filter the list by tag
- **So that** unrelated tasks don't distract me
- **Priority:** P1
- **Acceptance criteria:**
  - Given tasks with tags, when I click a tag chip, then only tasks with that tag are shown.

### US-008: Keyboard shortcuts

- **As a** keyboard-first user
- **I want** shortcuts for capture, toggle complete, and search
- **So that** I never need the mouse
- **Priority:** P2
- **Acceptance criteria:**
  - Given the app is focused, when I press the documented shortcuts, then the corresponding action runs.
