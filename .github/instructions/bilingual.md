# Bilingual (EN / JA) handling

The agent supports English and Japanese for **content**. Section
**headings** are kept in their canonical English form for v1, so the
validator's section manifest and template round-trip stay simple. Body
prose, comments, and examples are written in the chosen language.

> **Why English headings?** The validator policy is keyed on canonical
> heading names. Translating headings would require a bidirectional
> mapping and would couple validator policy to translation quality.
> v2 may add localized heading rendering with a translation map.

## Choosing the language

- The coordinator asks once at session start: `English` / `日本語`.
- The choice is stored in `specs/<slug>/.spec/state.json` as `language: en|ja`.
- Every specialist subagent receives `language` in its state packet.
- All generated **body content** uses the chosen language. **Headings** stay
  English. Front-matter `language:` field reflects the chosen language.

## Style guidance

### English

- Plain, declarative voice. Prefer "the system" or "the user" over "we".
- Keep sentences ≤ 25 words where practical.

### Japanese (日本語)

- 「ですます調」を基本とし、仕様書としての客観性を保ちます。
- 主語を省略しすぎないこと（曖昧さの原因になります）。
- 技術用語はカタカナ表記または英字表記の慣例に従います（下記の
  Tech-term allowlist を参照）。
- 1 文を冗長にしすぎず、複文は 2 文に分けて表現することを推奨します。

## Tech-term allowlist (used by the language-consistency rule)

These terms do **not** count as "wrong-language content" when they appear
in the opposite-language doc. The list is conservative; extend cautiously.

```
API APIs SDK CLI HTTP HTTPS REST GraphQL JSON YAML XML CSV TLS SSL
SQL NoSQL PostgreSQL MySQL SQLite MongoDB Redis
TypeScript JavaScript Python Go Rust Java C# Ruby PHP Kotlin Swift
Node.js Deno Bun Vite Webpack
Docker Kubernetes K8s Helm Terraform Ansible
GitHub GitLab Bitbucket VS Code IDE
OAuth OIDC JWT SSO RBAC ABAC MFA TOTP
CRUD MVC MVVM SOLID DRY KISS YAGNI TDD BDD
P0 P1 P2 SLO SLA SLI MTTR MTBF
TODO FIXME NOTE WARN ERROR DEBUG
```

## How the language-consistency rule works (validator)

- Severity: **warning** (not error) in v1.
- Per artifact, the rule reads `language:` from front-matter.
- For the body (excluding code fences, links, inline code, and the
  allowlist above), it samples runs of prose and flags long blocks
  that look like the opposite language.
- It is intentionally conservative: false positives are worse than
  false negatives because they slow contributors down.

## Front-matter contract

Every artifact MUST include `language: en` or `language: ja` in
front-matter. Mismatch with the parent spec's state is a warning, not an
error (users may legitimately mix; e.g., a JA spec with an EN appendix).
