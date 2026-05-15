---
title: "Todo App — Technical Design"
slug: todo-app
type: tech-design
language: en
status: final
created: 2026-05-14
updated: 2026-05-14
---

# Technical design: Todo App

## Overview

Vanilla TypeScript SPA backed by SQLite-WASM in IndexedDB. No framework, no router, no server.

## Context

The app runs entirely in a single browser tab. There are no servers, no APIs, and no third parties. Static assets are served from a static host (GitHub Pages or any CDN). After first load, the app makes zero network requests.

## Components

### UI Shell

- **Responsibility:** Render capture input, task list, search, and tag filters.
- **Inputs:** User keystrokes, click events.
- **Outputs:** DOM updates via a small render loop.

### Task Store

- **Responsibility:** Persist and query tasks via SQLite-WASM.
- **Inputs:** Method calls from the UI shell (createTask, listOpenTasks, markComplete, archive, search).
- **Outputs:** Promises resolving to typed records.

### Search Index

- **Responsibility:** Maintain an FTS5 index over task titles, descriptions, and tags.
- **Inputs:** Insert/update/delete events from the Task Store.
- **Outputs:** Substring match results back to the store's `search` method.

## Data flow

User keystroke in capture input → form submit → `Task Store.createTask()` → SQLite INSERT → FTS5 index update → store emits "tasksChanged" → UI re-renders open list. All synchronous in user-perceived terms.

## Sequences

**Create task:**

1. User presses Enter in capture input.
2. UI shell calls `store.createTask({ title })`.
3. Store INSERTs into `tasks`, then INSERTs into `tasks_fts` (FTS5).
4. Store emits `tasksChanged`.
5. UI re-renders open list.

**Search:**

1. User types in search input.
2. After 200 ms debounce, UI calls `store.search(query)`.
3. Store runs `SELECT … MATCH 'query*'` against `tasks_fts`, JOINs to `tasks`.
4. UI renders match list, replacing the open list view.

## Storage

SQLite-WASM via sql.js-httpvfs, persisted in IndexedDB. The full DB is held in memory; IndexedDB is the durability backstop. Schema details in `data-model.md`.

## APIs

No HTTP APIs. The Task Store exposes an in-process Promise API documented in `api-spec.md`.

## Cross-cutting concerns

- **Security:** No network calls after first load. No third-party scripts. All data stays local. CSP set to disallow inline scripts and remote sources.
- **Observability:** Console-only logs in development; suppressed in production. No telemetry.
- **Deployment:** Static files served from any host. No server-side runtime.
- **Configuration:** Compile-time constants in `src/config.ts`. No runtime config.

## Alternatives considered

- **Dexie.js (IndexedDB ORM):** simpler than SQLite, smaller bundle. Rejected because FTS5 is needed for the search story and Dexie lacks comparable text search.
- **Plain localStorage:** simplest. Rejected: 5 MB cap is too small for power users.
- **Cloud-synced backend (Firebase, Supabase):** richer, but violates "zero accounts, zero telemetry" goals.

## Open questions

- None. All decisions resolved before status was flipped to final.
