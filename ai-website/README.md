# AI Website Instructions

This folder defines implementation guidance for a simple website where users upload an image, GeoSpy API predicts likely location, and UI clearly explains where the photo was likely taken.

## Product Goal
- Keep upload flow very simple and fast.
- Return geolocation predictions with confidence and map context.
- Make results understandable for non-technical users.

## Tech Baseline
- Turbo monorepo.
- Apps: `apps/client` (Next.js) and `apps/api` (Deno).
- Shared package: `packages/shared` for schemas, constants, utilities, and business logic.
- UI: Tailwind + HeroUI.
- Validation: Valibot.
- Tests: Vitest for critical features.
- Hosting: Cloudflare.
- Deploy trigger: push to `main`.
- Git hooks: Lefthook (lint, test, commit message validation).
