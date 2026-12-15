# QRStudio — API contract sketch

The routes below are proposed contracts. Finalize request/response schemas, authentication, error codes and limits before implementation.

## Endpoints
POST /api/qr (create); GET /api/qr (list); GET /api/qr/:id; PATCH /api/qr/:id; DELETE /api/qr/:id; GET /r/:slug (public redirect); GET /api/qr/:id/analytics.

## Conventions
- JSON requests and responses unless a binary export is explicitly documented.
- Validate all inputs on the server.
- Use consistent errors: `{ "error": { "code": "...", "message": "...", "requestId": "..." } }`.
- Protected routes require authentication and ownership checks.
- Document pagination, rate limits, payload limits and idempotency.
- Never return internal errors, secrets or provider credentials.
