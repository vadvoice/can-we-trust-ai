# Architecture Context

## High-Level Flow
1. User uploads image in `client`.
2. `client` sends validated multipart request to `api`.
3. `api` validates payload, prepares image, calls GeoSpy provider service.
4. `api` normalizes result through shared business logic.
5. `api` returns concise response with location candidates and confidence.
6. `client` renders map + confidence UI with clear interpretation text.

## Layering
- **Client:** Presentation + interaction + optimistic states.
- **API Controller:** Request/response handling.
- **API Service:** GeoSpy integration and orchestration.
- **API Model/Repository:** Supabase persistence.
- **Shared Package:** Schemas, constants, normalization rules.
