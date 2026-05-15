---
title: "<Feature title> — API Spec"
slug: example-feature
type: api-spec
language: en
status: draft
created: <YYYY-MM-DD>
updated: <YYYY-MM-DD>
---

# API spec: <Feature title>

> Contract-level detail of the API surface. Pair with `tech-design.md`.

## Overview

<!-- What the API does and who consumes it. -->

[NEEDS CLARIFICATION: API overview]

## Conventions

- **Authentication:** [NEEDS CLARIFICATION: Scheme]
- **Authorization:** [NEEDS CLARIFICATION: Scope/role model]
- **Errors:** [NEEDS CLARIFICATION: Error envelope shape]
- **Pagination:** [NEEDS CLARIFICATION: Strategy]
- **Versioning:** [NEEDS CLARIFICATION: Strategy]
- **Rate limits:** [NEEDS CLARIFICATION: Targets]

## Endpoints

### <METHOD> /<path>

- **Summary:** [NEEDS CLARIFICATION: One-liner]
- **Auth:** [NEEDS CLARIFICATION: Required scopes/roles]
- **Request:**
  ```json
  { "field": "value" }
  ```
- **Response (2xx):**
  ```json
  { "field": "value" }
  ```
- **Errors:** [NEEDS CLARIFICATION: Status codes + meaning]
- **Notes:** <!-- optional -->

## Schemas

<!-- Reusable type definitions referenced above. -->

### <SchemaName>

```json
{ "field": "type" }
```

## Open questions

- [NEEDS CLARIFICATION: First open question]
