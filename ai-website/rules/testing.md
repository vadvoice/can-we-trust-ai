# Testing Rules

- Every new critical feature must include Vitest coverage.
- Test happy path and at least one failure mode for each endpoint.
- Test schema validation boundaries (invalid file type, oversized payload).
- Test result normalization logic in `packages/shared`.
- Keep tests deterministic; mock external GeoSpy calls.

## Critical Paths
- Upload request validation.
- GeoSpy API service mapping.
- Confidence parsing and ranking.
- User-facing response shape stability.
