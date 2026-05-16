---
paths:
  - "ai-website/**"
  - "apps/**"
  - "packages/**"
---

# Website Engineering Rules

- Source of truth: `ai-website/` (architecture, security, testing, deployment).
- Validate inputs with Valibot; use shared schemas from `packages/shared` when present.
- Prefer secure defaults: least privilege, no secrets in repo, safe error shapes.
- Add or update tests for critical paths (Vitest).
- Keep changes scoped; match existing monorepo patterns in `ai-website/monorepo/`.
