---
title: "Todo App"
slug: todo-app
type: spec
language: en
status: final
created: 2026-05-14
updated: 2026-05-14
---

# Spec: Todo App

> Example end-to-end output of the `spec` agent. Demonstrates a fully
> populated SDD core (`spec.md`, `plan.md`, `tasks.md`) plus all four
> optional artifacts. All artifacts are at `status: final`; the validator
> passes with zero errors.

## Overview

A local-first single-user todo manager: capture, complete, and search personal tasks from a browser, with no server, no account, and no telemetry.

## Problem

Personal task lists today are scattered across notes apps, email flags, sticky notes, and planning tools — each optimized for something other than fast capture. Users lose tasks in the gap between "I should do X" and "X is on my list."

## Users

Solo developers, freelancers, and individuals managing their own work. Single-user only; no collaboration in v1.

## Goals

- Task capture from cold start to saved in under 3 seconds (P95).
- All interactions complete in under 100 ms on a 5-year-old laptop.
- Works fully offline; data never leaves the device.
- Zero accounts, zero sign-up, zero telemetry.

## Non-goals

- Team collaboration, sharing, or sync between devices.
- Integrations with other tools (Slack, GitHub, calendar).
- Recurring tasks, scheduling, or reminders.
- Mobile native apps (browser-based only in v1).

## Constraints

- Browser environments only (Chromium, Firefox, Safari latest two majors).
- All persistence local to the device (IndexedDB).
- Bundle size budget: 500 KB gzip for the initial JS payload.

## Open questions

- None. All decisions resolved before status was flipped to final.
