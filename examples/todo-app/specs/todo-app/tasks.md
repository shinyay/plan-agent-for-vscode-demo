---
title: "Todo App — Tasks"
slug: todo-app
type: tasks
language: en
status: final
created: 2026-05-14
updated: 2026-05-14
---

# Tasks: Todo App

## Overview

Eight tasks deliver the v1 scope (P0 + P1). P2 polish is captured separately and not part of this DAG.

## Tasks

### TASK-001: Project scaffolding

- **Description:** Initialize a Vite + TypeScript project with strict tsconfig, ESLint, Prettier, Vitest, and Playwright. Wire `npm run build`, `test`, `lint`, and `e2e`.
- **Acceptance criteria:**
  - `npm run build` produces a working static bundle.
  - `npm test` runs and passes a placeholder test.
- **Dependencies:** none
- **Priority:** P0
- **Status:** todo
- **Issue:**

### TASK-002: SQLite-WASM integration

- **Description:** Add sql.js-httpvfs, IndexedDB-backed VFS, and the v1 schema (tasks, tags, task_tags, tasks_fts). Lazy-load the WASM after first paint.
- **Acceptance criteria:**
  - The WASM module loads and the schema is applied on first run.
  - The store is reachable via `import { store } from './store'` and exposes the methods in `api-spec.md`.
- **Dependencies:** TASK-001
- **Priority:** P0
- **Status:** todo
- **Issue:**

### TASK-003: Capture flow UI

- **Description:** Build the capture input, render it from inline HTML so the WASM doesn't block first paint, and wire it to `store.createTask`. Hit the < 3 s P95 cold-start-to-saved target.
- **Acceptance criteria:**
  - Cold load → typed task → Enter → IndexedDB write completes in < 3 s P95 on the dev laptop.
  - Escape clears the input without saving.
- **Dependencies:** TASK-001, TASK-002
- **Priority:** P0
- **Status:** todo
- **Issue:**

### TASK-004: Task list UI with completion

- **Description:** Render the open task list newest-first with checkboxes for completion. Re-render on `tasksChanged` events.
- **Acceptance criteria:**
  - Open list renders within 100 ms of first event.
  - Clicking the checkbox toggles `markComplete` and the row leaves the open view.
- **Dependencies:** TASK-003
- **Priority:** P0
- **Status:** todo
- **Issue:**

### TASK-005: Bulk archive

- **Description:** Add an "Archive done" button that calls `store.archive(ids)` for all completed tasks visible in the current view.
- **Acceptance criteria:**
  - Click → completed tasks leave the open view.
  - Archive view (separate route) shows them newest-first.
- **Dependencies:** TASK-004
- **Priority:** P0
- **Status:** todo
- **Issue:**

### TASK-006: Search via FTS5

- **Description:** Add a search input that, after 200 ms debounce, calls `store.search(query)` and renders matches in place of the open list. Clearing the input restores the open list.
- **Acceptance criteria:**
  - 3+ chars → matches render within 100 ms on a 5k-task corpus.
  - Cleared input restores open list within 100 ms.
- **Dependencies:** TASK-004
- **Priority:** P0
- **Status:** todo
- **Issue:**

### TASK-007: Tagging (P1)

- **Description:** Allow attaching free-form tags to a task at creation and from the task row. Render tag chips in list and search views.
- **Acceptance criteria:**
  - Tagged tasks show their tags in the row.
  - Clicking a tag chip filters the list to tasks with that tag.
- **Dependencies:** TASK-004
- **Priority:** P1
- **Status:** todo
- **Issue:**

### TASK-008: Test coverage gate

- **Description:** Add Vitest unit tests for the store API (each method) and Playwright E2E for capture / complete / search. Aim for 80% line coverage on the store module.
- **Acceptance criteria:**
  - `npm test` reports ≥ 80% line coverage on `src/store/**`.
  - `npm run e2e` runs the capture / complete / search flows and passes.
- **Dependencies:** TASK-002, TASK-003, TASK-004, TASK-005, TASK-006
- **Priority:** P0
- **Status:** todo
- **Issue:**

## Notes

P2 keyboard shortcuts and theme polish are captured for v1.1 and intentionally omitted from this DAG to keep v1 tightly scoped.
