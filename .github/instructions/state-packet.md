# State packet

The **state packet** is the structured payload the coordinator passes to
every specialist invocation. It is also persisted as
`specs/<slug>/.spec/state.json` so re-invocations and updates work
without depending on chat-conversation memory.

## Schema

```yaml
language: en | ja                         # set once at session start
flow: precise | rapid                     # set once at session start; switchable mid-session
slug: inventory-api                       # ^[a-z][a-z0-9-]{0,63}$ (see Slug grammar below)
spec_dir: specs/<slug>                    # MUST equal "specs/" + slug — see invariant below
mode: new | update                        # new spec or modifying existing
phase: spec | plan | tasks | issue-export # which phase the specialist runs
selected_artifacts:                       # which optional artifacts to generate
  - spec.md                               # always present in spec phase
  - prd.md                                # optional
  - user-stories.md                       # optional
  - plan.md                               # always present in plan phase
  - tech-design.md                        # optional
  - api-spec.md                           # optional
  - data-model.md                         # optional
  - tasks.md                              # always present in tasks phase
update_scope:                             # only present when mode=update
  files: [spec.md, plan.md]               # files to be modified
  sections:                               # heading paths to be modified
    - file: spec.md
      headings: [Goals, Constraints]
validation_mode: draft | review | final   # what severity threshold to enforce
```

## Flow modes (`flow` field)

The `flow` field controls the **friction-vs-precision tradeoff** for the
session. Two values are supported:

- **`precise`** — the default behaviour from v1: the validator runs after
  every phase, errors block handoff and trigger the repair loop, and
  specialists ask comprehensive clarifying questions (5–8 per phase).
  Use this when authoring production-quality specs.
- **`rapid`** — friction-minimal: the validator does **not** run between
  phases (so the repair loop never fires), and specialists ask only the
  1–2 most critical questions per phase, leaving everything else as
  `[NEEDS CLARIFICATION:]` markers. Use this when sketching a first-draft
  spec or rapid ideation.

### Behaviour matrix

| Aspect | `precise` | `rapid` |
|---|---|---|
| Validator between phases | After each phase | Never (skipped) |
| Repair loop | Up to 2 attempts | Disabled |
| Specialist Q&A intensity | 5–8 questions/phase | 1–2 critical only |
| Default for unresolved decisions | Ask the user | Auto-`[NEEDS CLARIFICATION:]` |
| `status: final` allowed | Yes when validator clean | **Refused** by coordinator until user runs `set flow precise` and validator is clean |
| Issue export safeguards | All preflights mandatory | All preflights mandatory (flow-independent) |

### Mid-session switching

The user can switch flows at any time using the coordinator's accepted
commands `set flow precise` or `set flow rapid`. The change takes effect
at the **next** specialist invocation; it does not retroactively validate
or re-question previously generated artifacts.

The user can also run `validate now` at any time, regardless of flow,
to manually invoke the validator on the current `<spec_dir>`.

### Backward compatibility

If a `.spec/state.json` does not contain `flow`, the coordinator treats
it as `flow: precise`. This preserves the v1 behaviour exactly for
existing sessions. New sessions always have `flow` populated explicitly
because the coordinator asks for it at Step 0.5 (right after the
language pick).

## Slug grammar (normative)

`slug` MUST match the regex `^[a-z][a-z0-9]*(-[a-z0-9]+)*$`
with the additional constraints:

- Starts with a lowercase letter.
- Lowercase letters and digits separated by single hyphens.
- No leading or trailing hyphen.
- No consecutive hyphens (e.g., `a--b` is rejected).
- Length 1–64 characters.

Reserved words (do not use): `templates`, `examples`, `scripts`, `docs`, `.spec`.

The coordinator enforces this when deriving the slug from a feature title.
**Specialists also re-check on entry** (defense in depth): if the slug
violates the grammar, the specialist stops and surfaces to the coordinator
without writing any files. The validator also enforces the same grammar
on `slug` front-matter — see `scripts/validator/rule_frontmatter.go`.

## `spec_dir` invariant

`spec_dir` MUST equal exactly the string `specs/` + `slug`. Any other
value is rejected.

This prevents an adversarial `.spec/state.json` (e.g., `spec_dir: /tmp/x`
or `spec_dir: ../../.github/workflows/evil`) from redirecting specialist
writes outside the intended directory.

## Required fields per phase

| Phase | Required | Optional |
|---|---|---|
| `spec` | language, **flow**, slug, spec_dir, mode, phase, selected_artifacts, validation_mode | update_scope (when mode=update) |
| `plan` | same as spec | same |
| `tasks` | same | same |
| `issue-export` | language, **flow**, slug, spec_dir, mode (`new` or `update`), phase, validation_mode, **repo** (`owner/name`), **labels** (list), **milestone** (optional) | dry_run (default true) |

> Notes:
> - `issue-export` accepts both `mode: new` and `mode: update` because it
>   is an additional phase that runs after the normal SDD pipeline, not a
>   modification of an existing spec.
> - `flow` is required in v2+. For v1 back-compat, a missing `flow` is
>   treated as `flow: precise` by the coordinator.

## Persistence rules

- The coordinator writes `.spec/state.json` BEFORE invoking a specialist.
- The specialist reads `.spec/state.json` on entry to confirm the packet
  it received in-prompt matches disk; if they diverge, prefer the
  in-prompt packet (the coordinator is authoritative for the current run).
- The specialist updates `phase` and any new `selected_artifacts` it
  generated, and writes `.spec/state.json` back before exiting.

## Why this exists

Subagents do **not** share context with the parent. Without an explicit
state packet, language pick / slug / selected artifacts could be lost
across phase transitions. The packet makes the contract obvious and the
file-on-disk lets retries / future updates work.

## Example: invoking `plan-writer`

```yaml
language: ja
flow: precise
slug: inventory-api
spec_dir: specs/inventory-api
mode: new
phase: plan
selected_artifacts: [spec.md, plan.md, tech-design.md, data-model.md]
validation_mode: draft
```
