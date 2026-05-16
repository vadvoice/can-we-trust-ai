# Shared Package Rules

## `packages/shared` Responsibilities
- Valibot schemas for API request/response contracts.
- Common constants (limits, confidence thresholds, error codes).
- Shared utilities (normalizers, formatters, guards).
- Common business logic used by both client and api.

## Boundaries
- No framework-specific imports from Next.js or Deno runtime internals.
- Keep shared code runtime-neutral and tree-shakable.
