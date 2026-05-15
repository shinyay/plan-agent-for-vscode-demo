---
title: "Todo App PRD"
slug: todo-app
type: prd
language: en
status: final
created: 2026-05-14
updated: 2026-05-14
---

# PRD: Todo App

## Overview

A browser-based, local-first personal todo manager that prioritizes capture speed and zero friction over collaboration features.

## Background

Existing personal task tools (notes apps, sticky notes, paid SaaS planners) optimize for either rich features or team workflows. Solo users pay a complexity tax for capabilities they never use, while losing the one thing that matters: capture latency.

## Problem statement

Users lose tasks because the cost of recording one is too high. Apps with sign-up flows, sync delays, or rich-formatting prompts add friction at the moment of capture. Evidence: in informal user interviews, 9/10 solo developers reported keeping ad-hoc TODOs in source comments because their dedicated todo app was "too much work to open."

## Goals and success metrics

| Goal | Metric | Target |
|---|---|---|
| Fast capture | P95 cold-start to saved task | < 3 seconds |
| Snappy UI | P95 interaction latency | < 100 ms |
| Offline reliability | Sessions usable without network | 100% |
| Privacy | Network requests after first load | 0 |

## Personas

- **Solo developer** — primary. Captures coding TODOs, errands, follow-ups.
- **Independent contractor** — captures client tasks, receipts to file.
- **Hobbyist tinkerer** — captures project ideas, parts to order.

## User stories summary

- Capture a task in seconds.
- Mark complete with one click.
- View today's open tasks.
- Search past tasks.
- Archive completed tasks.

Full stories with acceptance criteria are in `user-stories.md`.

## Functional requirements

### P0 (must have)

- Single-line task capture with no required fields beyond title.
- Local persistence via IndexedDB (survives browser restart).
- Completion toggle.
- View list of open tasks (most-recent first).
- Search by substring across open + archived.

### P1 (should have)

- Tag a task (free-form labels).
- Filter list by tag.
- Bulk-archive completed tasks.

### P2 (nice to have)

- Keyboard shortcuts for capture, toggle, search.
- Light/dark theme toggle.

## Non-functional requirements

- **Performance:** P95 interaction latency < 100 ms; cold start < 1 s.
- **Security:** No network calls after initial bundle load. No third-party scripts.
- **Reliability:** No data loss on browser crash or quota pressure (queue writes; surface quota warnings at 80%).
- **Accessibility:** WCAG 2.2 AA for keyboard navigation, color contrast, focus management.

## Constraints and assumptions

- Single-user, single-device. No identity layer.
- Browser support: latest two majors of Chromium, Firefox, Safari.
- 500 KB gzip JS budget for initial load.

## Out of scope

- Multi-device sync.
- Multi-user sharing or assignment.
- Recurring tasks, due dates, calendar integration.
- Native mobile apps.
- Cloud backup.

## Open questions

- None. All decisions resolved before status was flipped to final.

## Appendix

- See `tech-design.md` for architecture decisions.
- See `data-model.md` for the schema.
- See `api-spec.md` for the in-process store API surface.
