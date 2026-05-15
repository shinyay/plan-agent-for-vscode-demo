# Spec writing principles

These principles apply to every artifact the agent generates. They are the
guardrails for "what counts as a good spec" in this repository.

## 1. Clarity beats cleverness

- Plain language. Define terms on first use.
- One idea per sentence. One outcome per bullet.
- Prefer short concrete sentences over flowery prose.

## 2. No ambiguity

- Mark every unresolved decision as `[NEEDS CLARIFICATION: <question>]`.
- Better to write 10 markers than to invent 1 wrong answer.
- A spec at `status: final` MUST contain zero `[NEEDS CLARIFICATION:` markers.

## 3. Testable and observable

- Every goal has a metric and a target value.
- Every user story has at least one acceptance criterion (Given/When/Then or checklist).
- Every requirement is something a reviewer could check.

## 4. Scope discipline

- Always include an explicit **Non-goals** or **Out of scope** section.
- If something is "maybe in scope", make it a [NEEDS CLARIFICATION:].
- Cutting scope is a feature, not a failure.

## 5. INVEST stories

User stories should be:
- **I**ndependent — minimal coupling to other stories
- **N**egotiable — describe outcome, not implementation
- **V**aluable — to a real persona
- **E**stimable — small enough to size
- **S**mall — fits in one iteration
- **T**estable — has acceptance criteria

## 6. One source of truth per concern

- Don't duplicate API or schema details across `spec.md`, `plan.md`, and
  `api-spec.md`. Each artifact has its own concern; cross-link instead.
- The validator's section manifest defines required sections — don't add
  parallel sections in templates that the manifest doesn't know about
  (drift is checked by a round-trip test).

## 7. Conservative writes

- Never silently overwrite a section the user has manually edited.
  Detection is via section hashes in `.spec/sections.json`.
- Always confirm before destructive changes.

## 8. Traceability

- Tasks reference their originating user story and/or plan phase.
- When exported to GitHub Issues, every issue body includes the marker
  `Spec-Task-ID: <slug>/TASK-NNN` for stable cross-tool tracking.
