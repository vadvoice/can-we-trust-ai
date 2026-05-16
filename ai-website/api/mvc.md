# API Rules (Deno MVC)

## MVC Expectations
- **Controller:** parse/validate request, map response codes.
- **Service:** GeoSpy integration and domain orchestration.
- **Model/Repository:** Supabase read/write operations.

## Best Practices
- Keep controllers thin.
- Keep external API mapping in service adapters.
- Centralize error mapping and response contracts.
- Enforce timeout and retry policy for GeoSpy requests.
