---
title: "Todo App — Store API"
slug: todo-app
type: api-spec
language: en
status: final
created: 2026-05-14
updated: 2026-05-14
---

# API spec: Todo App store

> The Task Store has no HTTP surface. This document describes the
> in-process Promise API the UI shell consumes. It is included to
> demonstrate how the validator handles the `api-spec` type.

## Overview

The Task Store is an in-process module. Methods return Promises and emit `tasksChanged` events for re-render.

## Conventions

- **Authentication:** None (single-user, local-only).
- **Authorization:** None.
- **Errors:** Methods reject with a typed `StoreError` whose `code` is one of `quota_exceeded`, `not_found`, `invalid_input`, `db_error`.
- **Pagination:** `listOpenTasks` and `search` accept `{ limit, offset }`; defaults `limit=100, offset=0`.
- **Versioning:** No public versioning yet; the API is internal to the app bundle.
- **Rate limits:** None.

## Endpoints

### method `createTask({ title, tags? })`

- **Summary:** Insert a new open task.
- **Auth:** None.
- **Request:**
  ```json
  { "title": "Pay invoice", "tags": ["work"] }
  ```
- **Response (2xx):**
  ```json
  { "id": "uuid", "title": "Pay invoice", "tags": ["work"], "created_at": "2026-05-14T01:23:45Z", "completed_at": null, "archived_at": null }
  ```
- **Errors:** `invalid_input` (empty title, > 1000 chars), `quota_exceeded`, `db_error`.

### method `listOpenTasks({ limit?, offset? })`

- **Summary:** Return open tasks newest-first.
- **Request:** `{ "limit": 100, "offset": 0 }`
- **Response:**
  ```json
  { "tasks": [ { "id": "uuid", "title": "...", "tags": [], "created_at": "..." } ], "total": 42 }
  ```
- **Errors:** `db_error`.

### method `markComplete({ id, complete })`

- **Summary:** Toggle a task between open and completed.
- **Request:** `{ "id": "uuid", "complete": true }`
- **Response:** updated `Task` (see `createTask`).
- **Errors:** `not_found`, `db_error`.

### method `archive({ ids })`

- **Summary:** Bulk-archive completed tasks.
- **Request:** `{ "ids": ["uuid1", "uuid2"] }`
- **Response:** `{ "archived": 2 }`
- **Errors:** `not_found`, `db_error`.

### method `search({ query, limit?, offset? })`

- **Summary:** FTS5 substring search across open + archived tasks.
- **Request:** `{ "query": "invoice", "limit": 100 }`
- **Response:** same shape as `listOpenTasks`.
- **Errors:** `invalid_input` (query < 2 chars), `db_error`.

## Schemas

### Task

```json
{
  "id": "string (uuid v4)",
  "title": "string (1..1000 chars)",
  "tags": ["string"],
  "created_at": "string (ISO8601)",
  "completed_at": "string (ISO8601) | null",
  "archived_at": "string (ISO8601) | null"
}
```

### StoreError

```json
{
  "code": "quota_exceeded | not_found | invalid_input | db_error",
  "message": "string"
}
```

## Open questions

- None. All decisions resolved before status was flipped to final.
