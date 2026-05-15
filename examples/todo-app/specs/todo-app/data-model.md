---
title: "Todo App — Data Model"
slug: todo-app
type: data-model
language: en
status: final
created: 2026-05-14
updated: 2026-05-14
---

# Data model: Todo App

## Overview

Three SQLite tables: `tasks`, `tags`, and a `task_tags` join. One FTS5 virtual table mirrors searchable columns.

## Entities

### tasks

| Field | Type | Constraints | Notes |
|---|---|---|---|
| id | TEXT | PRIMARY KEY | UUID v4 |
| title | TEXT | NOT NULL, length 1..1000 | |
| created_at | TEXT | NOT NULL | ISO8601 |
| completed_at | TEXT | NULL | ISO8601 |
| archived_at | TEXT | NULL | ISO8601 |

### tags

| Field | Type | Constraints | Notes |
|---|---|---|---|
| id | TEXT | PRIMARY KEY | UUID v4 |
| name | TEXT | NOT NULL UNIQUE | Free-form, lowercased |

### task_tags

| Field | Type | Constraints | Notes |
|---|---|---|---|
| task_id | TEXT | FK → tasks.id ON DELETE CASCADE, PRIMARY KEY (with tag_id) | |
| tag_id | TEXT | FK → tags.id ON DELETE CASCADE, PRIMARY KEY (with task_id) | |

### tasks_fts (virtual)

FTS5 table covering `(title, tag_names)` for substring search. Maintained by triggers on `tasks` and `task_tags`.

## Relationships

- `tasks` 1—N `task_tags` N—1 `tags` (many-to-many).
- `tasks_fts` mirrors `tasks` 1—1 (one FTS row per task).

## Indexes and constraints

- `tasks`: index on `(completed_at)` (partial, where `completed_at IS NULL`) for the open-list query.
- `tasks`: index on `(created_at DESC)` for newest-first ordering.
- `tags`: unique on `name`.
- `task_tags`: composite primary key prevents duplicate associations.
- FTS5 triggers maintain `tasks_fts` synchronously on INSERT/UPDATE/DELETE.

## Migration notes

This is the v1 schema; no migrations needed yet. v2 schema changes (e.g., adding `due_at`) will use a `schema_version` table populated at first run, with a migration runner in `src/store/migrate.ts`.

## Open questions

- None. All decisions resolved before status was flipped to final.
