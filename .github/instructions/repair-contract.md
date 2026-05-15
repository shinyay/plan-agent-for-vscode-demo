# Repair contract

Defines who owns what and what happens when the validator finds problems.

> **Flow-mode interaction.** Everything in this document applies when
> `flow: precise` is active. Under `flow: rapid`, the coordinator does
> NOT invoke the validator between phases, so the repair loop never
> fires. Validator output is only consulted when the user explicitly
> runs `validate now` (and the result is presented as advisory; no
> automatic repair). See `state-packet.md` for the full flow-mode
> behaviour matrix.

## Ownership

- **Coordinator** (`spec.agent.md`):
  - Owns orchestration, language pick, slug derivation, state packet
    construction, validator invocation, and the repair loop.
  - **Does NOT write spec files directly.** All file writes are
    delegated to specialists.
  - Owns user interaction (asks for confirmation, presents validator
    findings, presents diffs, handles handoffs / prose phase control).
- **Specialists** (`spec-writer`, `plan-writer`, `task-writer`, `issue-exporter`):
  - Own the artifacts they generate (and only those).
  - May not edit files outside their `selected_artifacts` for the current
    state packet.
  - May not modify `.spec/state.json` except to update `phase` and
    confirm `selected_artifacts`.
  - May not run `gh` or shell commands except where their own contract
    permits (only `issue-exporter` runs `gh`, and only with argument
    arrays — see `prompt-injection-policy.md`).

## Validator output contract

Every validator invocation produces JSON with this shape:

```json
{
  "passed": false,
  "errors": [
    {
      "file": "specs/inventory-api/spec.md",
      "rule": "needs-clarification",
      "severity": "error",
      "line": 42,
      "section": "Goals",
      "message": "[NEEDS CLARIFICATION:] markers must be resolved at status=final"
    }
  ],
  "warnings": [],
  "info": []
}
```

The coordinator parses this JSON, **not** the human-readable output, when
deciding whether to repair.

## Repair loop

```
phase output written  ───► validator runs
                              │
                  ┌───────────┴────────────┐
                  ▼                        ▼
            errors == 0                errors > 0
                  │                        │
            move to handoff       attempt N <= 2 ?
                                          │
                              ┌───────────┴──────────┐
                              ▼                      ▼
                          yes (re-invoke)       no (escalate)
                              │                      │
                              ▼                      ▼
                  same specialist runs again  ask user with the
                  with state packet + the     specific failing
                  validator JSON + a clear    section + the
                  "fix only the failing       suggested wording
                  sections" instruction
```

Rules:
- The repair invocation passes the **same** state packet plus a
  `repair_focus: { files, sections, validator_json }` payload.
- **Findings are routed by artifact owner, not by current phase.** If
  validator findings reference `spec.md` after Phase 2, they go to
  `spec-writer`, not `plan-writer`. The owner table:
  - `spec.md` / `prd.md` / `user-stories.md` → `spec-writer`
  - `plan.md` / `tech-design.md` / `api-spec.md` / `data-model.md` → `plan-writer`
  - `tasks.md` → `task-writer`
  - When a single repair pass spans multiple owners, the coordinator
    invokes each in turn (still bounded by the per-phase repair budget).
- The specialist must edit ONLY the failing sections of its OWN
  artifacts. Editing anything else is a contract violation; if a
  finding points outside the specialist's owned set, it must stop and
  return the misrouted finding to the coordinator.
- After **2 failed repairs**, the coordinator escalates: present the
  validator findings verbatim and ask the user how to proceed.
- Escalation is for **semantic ambiguity** the agent cannot self-correct;
  mechanical formatting fixes should always be repairable.

### `repair_focus` vs `artifact_retry` (terminology)

These are two **distinct** payloads with different semantics:

- **`repair_focus: { files, sections, validator_json }`** — validator-
  driven repair. Subject to the per-phase 2-attempt budget. **Only
  fires in `flow: precise`** (or after a `validate now` + `repair
  validation findings` invocation).
- **`artifact_retry: { missing: [...] }`** — recovery from a specialist
  returning without writing an expected file (an IO/postcondition
  problem, not a validator finding). Allowed in **both** `flow: precise`
  and `flow: rapid`. Does NOT consume `repair_attempts`. Capped at one
  retry per missing file before escalation.

## Failure modes the contract handles

| Failure | Who handles it |
|---|---|
| Required section missing | Specialist (repair) |
| `[NEEDS CLARIFICATION:` left in `status: final` | User (escalation; agent never invents answers) |
| Empty section body | Specialist (repair, fill with content) |
| Task ID collision | Specialist (repair, renumber) |
| Internal link broken | Specialist (repair, fix path) |
| Language mismatch | Warning only — no repair loop |
| File doesn't exist when expected | Coordinator (re-invoke from scratch) |
