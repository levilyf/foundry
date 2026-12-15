# ChartShot — API sketch
POST /v1/charts — validate and render chart config.
GET /v1/usage — return current usage.
POST /v1/keys — create API key (show once; store hash).
DELETE /v1/keys/:id — revoke key.
Define exact chart schema, dimensions, formats, quotas, idempotency and error codes before implementation. Never expose internal stack traces.