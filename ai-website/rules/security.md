# Security Rules

- Validate every input with Valibot at API boundary.
- Enforce file size, mime type, and extension allowlist for uploads.
- Strip metadata when needed and never trust client-provided file names.
- Use rate limiting and request size limits to prevent abuse.
- Keep GeoSpy/Supabase secrets in environment variables only.
- Never log raw secrets or full sensitive payloads.
- Return sanitized error messages to clients.
