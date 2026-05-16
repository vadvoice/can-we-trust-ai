# Turbo Monorepo Structure

```txt
apps/
  client/   # Next.js frontend
  api/      # Deno backend (MVC)
packages/
  shared/   # valibot schemas, utils, constants, business logic
```

## Turbo Guidance
- Cache test/lint/build tasks to speed CI.
- Use pipeline dependencies so `shared` changes trigger dependent app checks.
- Keep app-specific config inside each app; keep cross-app logic in `shared`.
