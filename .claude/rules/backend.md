---
paths:
  - "**/{api,server,routes,controllers,handlers,services,middleware}/**"
  - "**/*.{py,go,java,kt,rb,php,cs,rs}"
---

# Backend and API standards

- Maintain clear service and module boundaries.
- Validate every incoming request (shape, types, ranges, sizes) at the boundary.
- Enforce authorization at the correct layer, on every endpoint, for every resource accessed.
- Use correct HTTP status codes and a consistent error response format.
- Never leak internal exceptions, stack traces, or query details to clients.
- Preserve API contracts. Breaking changes need versioning or explicit approval.
- Use transactions where multiple writes must succeed or fail together.
- Make retryable operations idempotent (idempotency keys, upserts, unique constraints).
- Avoid N+1 queries; check the queries an endpoint actually issues.
- Paginate collections that can grow; cap page sizes.
- Protect against resource exhaustion: timeouts, body size limits, rate limits, bounded queues.
- Log enough to diagnose failures, never secrets or personal data.
