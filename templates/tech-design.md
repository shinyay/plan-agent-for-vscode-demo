---
title: "<Feature title> — Technical Design"
slug: example-feature
type: tech-design
language: en
status: draft
created: <YYYY-MM-DD>
updated: <YYYY-MM-DD>
---

# Technical design: <Feature title>

> Architecture-level detail. Use when `plan.md`'s summary is not enough.

## Overview

<!-- 2-3 sentence summary. -->

[NEEDS CLARIFICATION: Design overview]

## Context

<!-- What surrounds this system? Upstream/downstream consumers, data sources, dependencies. -->

[NEEDS CLARIFICATION: System context]

## Components

<!-- Each component: responsibility, owner, interfaces in/out, key decisions. -->

### <Component A>

- **Responsibility:** [NEEDS CLARIFICATION: What it does]
- **Inputs:** [NEEDS CLARIFICATION: Sources]
- **Outputs:** [NEEDS CLARIFICATION: Sinks]
- **Notes:** <!-- optional -->

## Data flow

<!-- Narrative or diagram of how data moves through the system. -->

[NEEDS CLARIFICATION: Data flow]

## Sequences

<!-- Key interaction flows; include error/retry paths. -->

[NEEDS CLARIFICATION: Key sequence]

## Storage

<!-- Datastores used and why. Link to data-model.md for schema. -->

[NEEDS CLARIFICATION: Storage]

## APIs

<!-- Public surface. Link to api-spec.md for endpoint detail. -->

[NEEDS CLARIFICATION: API surface]

## Cross-cutting concerns

- **Security:** [NEEDS CLARIFICATION: Authn/authz, secrets, threat model link]
- **Observability:** [NEEDS CLARIFICATION: Logs, metrics, traces, SLOs]
- **Deployment:** [NEEDS CLARIFICATION: Topology, rollout, rollback]
- **Configuration:** [NEEDS CLARIFICATION: Config surface, defaults]

## Alternatives considered

<!-- For each: option, pros, cons, why rejected. -->

- **[NEEDS CLARIFICATION: Alternative]** — [NEEDS CLARIFICATION: Why not chosen]

## Open questions

- [NEEDS CLARIFICATION: First open question]
