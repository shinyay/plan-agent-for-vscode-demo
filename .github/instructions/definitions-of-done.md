# Definitions of done (per spec type)

A document is **done** when the validator passes at the document's declared
`status` level. Use this checklist when judging whether to flip a doc to
`status: final`.

> **Flow-mode requirement.** Flipping a document to `status: final`
> requires `flow: precise` to be active, because the coordinator must
> run the validator and confirm zero errors before honoring the
> request. If `flow: rapid` is active, the coordinator refuses the
> flip and asks the user to first run `set flow precise` and (if
> needed) iterate on validator findings. Use this checklist with that
> precondition in mind.

## All spec types

- [ ] Front-matter contains all required fields: `title`, `slug`, `type`,
      `language`, `status`, `created`, `updated`.
- [ ] All required sections from `scripts/validator/manifest.yml` are present.
- [ ] No empty section bodies.
- [ ] No `[NEEDS CLARIFICATION:` markers (when `status: final`).
- [ ] All internal Markdown links resolve.
- [ ] Section hashes recorded in `.spec/sections.json` after generation.

## `spec.md`

- [ ] One concrete problem, not a wish list.
- [ ] At least one measurable goal with a target.
- [ ] Non-goals are explicit; "we are not doing X" is named.
- [ ] Constraints separate from goals.

## `prd.md`

- [ ] Goals table has metric AND target for every row.
- [ ] At least one P0 functional requirement.
- [ ] At least one non-functional requirement category populated.
- [ ] Out of scope is explicit.

## `user-stories.md`

- [ ] Every story has `As a … I want … So that …`.
- [ ] Every story has at least one acceptance criterion.
- [ ] Story IDs follow `US-NNN` and are unique within the file.

## `plan.md`

- [ ] Approach explicitly chosen; alternatives at least named.
- [ ] At least one implementation phase.
- [ ] Risks table populated; each risk has a mitigation.

## `tech-design.md`

- [ ] At least two components with responsibilities.
- [ ] Data flow described in prose or diagram.
- [ ] Cross-cutting concerns: security AND observability covered.
- [ ] Alternatives section names at least one rejected option with why.

## `api-spec.md`

- [ ] Conventions section: auth, errors, pagination, versioning all answered.
- [ ] Each endpoint: method, path, summary, request shape, response shape, errors.
- [ ] Schemas referenced by endpoints are defined.

## `data-model.md`

- [ ] Each entity table populated; PK identified.
- [ ] Relationships described with cardinality.
- [ ] Indexes and constraints called out.
- [ ] Migration notes present (even if "n/a — new table").

## `tasks.md`

- [ ] Every task ID matches `TASK-NNN` and is unique within the file (validator-enforced).
- [ ] Every task has at least one acceptance criterion.
- [ ] Every task lists dependencies (or `none`).
- [ ] Every task has priority (`P0|P1|P2`) and status.
- [ ] Tasks form a DAG (no cycles); **task-writer enforces this** before
      writing the file. Validator v1 only checks ID format/uniqueness; cycle
      detection is the agent's responsibility.
