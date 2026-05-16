# Coding Rules

- Use TypeScript everywhere possible (Next.js + Deno compatible tooling).
- Keep functions small and explicit; avoid hidden side effects.
- Prefer pure shared utilities in `packages/shared`.
- Do not duplicate schemas or constants across apps.
- Use descriptive naming for geolocation concepts (`prediction`, `confidenceScore`, `candidateLocation`).
- Document non-obvious business decisions with short comments.
