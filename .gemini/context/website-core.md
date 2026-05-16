# Website Core

Primary instruction source:
- `ai-website/README.md`
- `ai-website/context/product.md`
- `ai-website/context/stack.md`
- `ai-website/context/architecture.md`
- `ai-website/rules/coding.md`
- `ai-website/rules/security.md`
- `ai-website/rules/testing.md`
- `ai-website/monorepo/structure.md`
- `ai-website/monorepo/shared.md`
- `ai-website/client/ux.md`
- `ai-website/api/mvc.md`
- `ai-website/workflows/features.md`
- `ai-website/workflows/lefthook.md`
- `ai-website/workflows/deployment.md`

Default technical constraints:
- Turbo monorepo (`apps/client`, `apps/api`, `packages/shared`).
- Client uses Next.js + Tailwind + HeroUI with lazy loading strategy.
- API uses Deno and MVC boundaries.
- Shared package holds schemas, constants, utilities, business logic.
- All critical new features require Vitest coverage.
- Deployment target is Cloudflare via `main`.
