---
name: core-contract-engineering
description: "Versioned API/event schema engineering, compatibility, security review and documentation."
---

# core-contract-engineering

Read AGENTS.md when present, README, actual manifests, public contracts and existing tests before edits.

Preserve OpenAPI/AsyncAPI and versioned public contract authority; do not encode private provider implementation details. Review breaking changes, required fields, status/error semantics, tenant isolation, examples and consumer compatibility. Run existing schema and compatibility checks.

- Prefer existing conventions and a narrow, reviewable change. Do not introduce a framework, dependency or workflow solely to apply this skill. Protect credentials and private data; never make unsupported compatibility or security claims.
- Test observable behavior or contract compatibility at the cheapest reliable layer. Distinguish genuine behavioral evidence from static schema/architecture checks; report exact commands, results and any checks not run. Preserve required gates.
- For Persian technical content, use natural, audience-appropriate writing, consistent glossary and correct orthography. Preserve the original meaning, facts, uncertainty, technical identifiers, URLs and code. Explain actor, preconditions, action and actual outcome; distinguish unknown, denied and failed states. Do not invent capabilities.
- Authorized maintainers may consult the canonical private Core skill catalog for deeper engineering and Persian writing guidance; do not copy private source into this public repository. This is independently usable public-safe local guidance, not a mirror of the N5 package.
