# Feature Delivery Workflow

1. Define feature scope and security implications.
2. Add/update Valibot schemas in `packages/shared`.
3. Implement API MVC path (controller -> service -> model/repository).
4. Implement client UI with lazy loading for non-critical sections.
5. Add Vitest tests for critical scenarios.
6. Pass Lefthook checks.
7. Merge to `main` for Cloudflare deployment.
