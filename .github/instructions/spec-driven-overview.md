# Spec-Driven Development overview

The agent runs a three-phase pipeline. Each phase produces files under
`specs/<slug>/` and ends with a validator pass (in `flow: precise`) and
a handoff to the next phase (or a fallback prose prompt if handoffs
aren't supported on the current surface).

```
Phase 1: SPEC  →  Phase 2: PLAN  →  Phase 3: TASKS  →  (opt) Issue export
   what & why     how (technical)     execution units
```

## Flow modes (precise / rapid)

The pipeline runs in one of two **flow modes**, chosen at session start
and switchable mid-session via `set flow precise` / `set flow rapid`:

- **`precise`** (default for v1 back-compat) — comprehensive Q&A,
  validator runs after each phase, repair loop active. Use for
  production-quality specs.
- **`rapid`** — minimal Q&A (1–2 critical questions per phase),
  validator skipped between phases (`validate now` runs it manually),
  repair loop disabled. Use for first-draft sketching and ideation.

Both modes share the same templates, file layout, sidecar files
(`.spec/state.json`, `.spec/sections.json`, `.spec/issues.json`), and
all issue-export safety preflights. The difference is purely how
strictly the coordinator enforces validator findings and how many
clarifying questions specialists ask.

See `state-packet.md` for the full behaviour matrix.

## Phase 1 — Spec (the *what / why*)

**Owner:** `spec-writer` subagent.
**Always produces:** `specs/<slug>/spec.md`.
**Optionally produces:** `prd.md`, `user-stories.md` (per state packet
`selected_artifacts`).

The agent asks clarifying questions about the problem, target users,
success metrics, scope boundaries, and known constraints. Anything
unresolved is recorded as `[NEEDS CLARIFICATION:]`.

## Phase 2 — Plan (the *how*)

**Owner:** `plan-writer` subagent.
**Always produces:** `specs/<slug>/plan.md`.
**Optionally produces:** `tech-design.md`, `api-spec.md`, `data-model.md`.

The agent reads `spec.md`, asks about technical constraints, existing
stack, performance/scale targets, and chooses an approach. Detailed design
goes to the supporting artifacts when selected.

## Phase 3 — Tasks (execution)

**Owner:** `task-writer` subagent.
**Always produces:** `specs/<slug>/tasks.md`.

The agent reads `plan.md` and breaks the work into tasks with stable IDs
(`TASK-NNN`), acceptance criteria, dependencies, and priorities.

## Optional — GitHub Issue export

**Owner:** `issue-exporter` subagent.
**Produces:** GitHub Issues + updated `tasks.md` annotations + persistent
`specs/<slug>/.spec/issues.json` manifest.

Idempotent and resumable; safe-by-default with a dry-run preview.

## Validator after each phase (precise mode only)

In `flow: precise`, after every phase the coordinator runs `validator
validate-all specs/<slug>/`. On error, the coordinator re-invokes the
same specialist with the validation JSON and the state packet for
repair (max 2 attempts). After that, the user is asked. See
`repair-contract.md`.

In `flow: rapid`, the coordinator skips this step entirely. The user
can still trigger validation manually with the `validate now` command,
which runs the validator against `<spec_dir>` and presents findings as
advisory information (no automatic repair).

## Status field

Every artifact carries `status: draft | review | final` in front-matter.
The validator escalates rule severity as status increases. `final` is
**user-declared** — the agent never auto-flips to `final`.

In `flow: rapid`, the coordinator additionally **refuses** to flip a
document to `status: final` without first running `set flow precise`
and confirming the validator is clean. This prevents users from
accidentally marking under-validated specs as canonical.

## Where state lives

- **Per-spec state:** `specs/<slug>/.spec/state.json` (current language,
  flow, mode, selected_artifacts, current phase) — see `state-packet.md`.
- **Section hashes:** `specs/<slug>/.spec/sections.json` — used for
  diff-aware updates so manual edits aren't silently overwritten.
- **Issue manifest:** `specs/<slug>/.spec/issues.json` — used by
  `issue-exporter` for idempotent/resumable export.
