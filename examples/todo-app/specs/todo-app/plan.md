---
title: "Todo App — Plan"
slug: todo-app
type: plan
language: en
status: final
created: 2026-05-14
updated: 2026-05-14
---

# Plan: Todo App

## Overview

Build a single-page web app backed by SQLite-WASM in IndexedDB. Capture latency dominates the design; everything else is secondary.

## Approach

A minimal vanilla-TypeScript SPA (no UI framework) with sql.js-httpvfs for SQLite-in-the-browser. Keeping the framework surface small fits the 500 KB budget and reduces maintenance. UI updates use a single render loop driven by a small reactive store.

## Architecture summary

Three components: a UI shell, a task store backed by SQLite-WASM, and a search index built on FTS5. See `tech-design.md` for details.

## Data model summary

Two entities: `Task` and `Tag`, joined by a many-to-many table. See `data-model.md` for the full schema.

## API surface summary

The store exposes a small synchronous-feeling Promise API: `createTask`, `listOpenTasks`, `markComplete`, `archive`, `search`. There is no HTTP API. See `api-spec.md` for details.

## Implementation phases

1. **Phase 1 — Skeleton.** Project scaffolding, build pipeline, empty UI shell.
2. **Phase 2 — Capture.** Task creation flow + persistence, hitting the < 3 s capture target.
3. **Phase 3 — List & complete.** Render open list, completion toggle, archive bulk.
4. **Phase 4 — Search.** FTS5-backed substring search.
5. **Phase 5 — Tagging (P1).** Tag entity, filter chips.
6. **Phase 6 — Polish (P2).** Keyboard shortcuts, theme.

## Risks and mitigations

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| SQLite-WASM bundle exceeds budget | medium | high | Lazy-load SQLite after first paint; pre-render the capture input from inline HTML so capture doesn't block on WASM. |
| IndexedDB quota pressure | low | high | Surface quota warning at 80%; add export-to-JSON before quota errors. |
| FTS5 index bloat slowing inserts | low | medium | Batch index updates; profile against 10k-task corpus. |
| Cross-browser SQLite-WASM bugs | medium | medium | Test on each target browser per release; keep a no-FTS fallback path. |

## Open questions

- None. All decisions resolved before status was flipped to final.
