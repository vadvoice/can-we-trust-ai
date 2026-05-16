# Deployment Workflow

- Primary environment hosted on Cloudflare.
- Merge or push to `main` triggers deployment pipeline.
- Required checks before deploy:
  - Lint passes
  - Vitest critical suite passes
  - Build passes for `client` and `api`
- Rollback strategy: redeploy previous green artifact.
