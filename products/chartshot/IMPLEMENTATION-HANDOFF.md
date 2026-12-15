# ChartShot — Implementation Handoff

**Status:** Proposed technical contract. Renderer feasibility and willingness to pay remain open until benchmarked and tested.  
**Primary principle:** Public API accepts a constrained chart description, never executable JavaScript.

## 1. P0 product contract

ChartShot provides a versioned HTTP API that converts bounded structured chart data into an SVG image. P0 chart types: bar, line, pie/doughnut and scatter. P0 output: SVG only. PNG/PDF are deferred until a safe, compatible rasterization path is proven.

This is a deliberate scope decision: a Worker can construct safe SVG strings without running a browser or arbitrary JavaScript. Do not claim PNG support until an actual renderer proof passes in the target runtime.

## 2. API surface

Base path: `/v1`.

### Render
`POST /v1/charts`

Headers:
- `Authorization: Bearer <api_key>`
- `Content-Type: application/json`
- Optional `Idempotency-Key` for retry-safe render creation.

Request:
```json
{
  "type": "bar",
  "title": "Monthly signups",
  "labels": ["Jan", "Feb", "Mar"],
  "datasets": [{ "label": "Signups", "data": [120, 168, 143] }],
  "theme": "foundry-light",
  "size": { "width": 1200, "height": 675 },
  "format": "svg"
}
```

Success:
- `200 OK`
- `Content-Type: image/svg+xml; charset=utf-8`
- `X-ChartShot-Request-Id`
- `X-ChartShot-Usage-Units: 1`

Error envelope:
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The chart request is invalid.",
    "request_id": "req_opaque",
    "details": [{ "path": "datasets[0].data", "code": "LENGTH_MISMATCH", "message": "Data length must equal labels length." }]
  }
}
```

### Account endpoints
- `POST /v1/keys`: create a key; return raw key once.
- `GET /v1/keys`: list key metadata (prefix, created_at, last_used_at, revoked_at); never return raw key.
- `DELETE /v1/keys/:key_id`: revoke key.
- `GET /v1/usage?from=YYYY-MM-DD&to=YYYY-MM-DD`: daily successful render counts and rejected request counts.
- `GET /v1/health`: public liveness only; no secrets or account data.

P0 dashboard may use cookie-based session endpoints, but API-key authentication and browser session authentication MUST remain separate.

## 3. Initial validation limits

These are proposed safe defaults for first implementation, not market promises. Benchmark and revise before public launch.

| Constraint | Proposed initial maximum |
|---|---:|
| JSON request body | 64 KiB |
| Width / height | 1,600 px each |
| Total output pixels | 1.5 million |
| Labels | 40 |
| Datasets | 5 |
| Data points per dataset | 40 |
| Title length | 120 chars |
| Dataset label length | 60 chars |
| Numeric value | finite; absolute value <= 1e12 |
| Theme | fixed allowlist |
| Format | `svg` only in P0 |

Reject NaN, Infinity, mismatched label/data lengths, empty required arrays, unsupported properties, unsupported chart types and invalid dimensions. Unknown properties MUST return a validation error; do not silently pass them to a renderer.

## 4. SVG rendering contract

Implement a pure renderer from normalized data to SVG primitives.

- Escape XML text and attribute values.
- Never concatenate untrusted values into tag names, CSS, event attributes or URLs.
- Do not accept raw SVG, HTML, CSS or script fields.
- Use a fixed palette/theme registry.
- Set explicit viewBox, width, height and accessible title/description.
- Limit path/element count.
- Avoid external image/font references.
- Do not use `foreignObject`, event attributes or script-capable SVG features.
- Return `Content-Security-Policy: default-src 'none'` on SVG preview route if served as a document.
- Set `X-Content-Type-Options: nosniff`.
- Test output with malicious strings such as `<script>`, quotes, ampersands and URL-like text.

The renderer MUST be deterministic for the same normalized input and renderer version. Record a renderer version in usage metadata.

## 5. Data model

Minimum D1 entities:

### api_keys
- `id` TEXT primary key (opaque random).
- `account_id` TEXT not null, indexed.
- `key_prefix` TEXT not null.
- `key_hash` TEXT unique not null.
- `created_at` INTEGER not null.
- `last_used_at` INTEGER nullable.
- `revoked_at` INTEGER nullable.

### render_requests
- `id` TEXT primary key.
- `account_id` TEXT not null, indexed.
- `api_key_id` TEXT not null, indexed.
- `idempotency_key_hash` TEXT nullable.
- `request_hash` TEXT not null.
- `chart_type` TEXT not null.
- `format` TEXT not null.
- `renderer_version` TEXT not null.
- `status` TEXT not null.
- `created_at` INTEGER not null.
- `duration_ms` INTEGER nullable.
- `error_code` TEXT nullable.

### usage_ledger
- `id` TEXT primary key.
- `account_id` TEXT not null, indexed.
- `render_request_id` TEXT unique not null.
- `units` INTEGER not null.
- `event_type` TEXT not null.
- `created_at` INTEGER not null.

Never store raw API keys or full chart data by default. If request replay/history is later added, it requires an explicit retention and privacy decision.

## 6. API key rules

- Generate at least 256 bits of cryptographic randomness.
- Show raw key only once.
- Store a keyed hash or strong cryptographic hash with server-side secret/pepper; never store raw key.
- Compare hashes safely.
- Support immediate revocation.
- Rate-limit invalid-key attempts.
- Redact Authorization header from all logs.
- Never place API keys in query strings or browser bundles.
- Scope each key to an account; add scopes only when needed.

## 7. Billing and usage semantics

P0 usage unit: one successful render response. Validation failures and renderer failures are not counted as successful render units. Abuse/rate-limit requests are tracked separately for operations monitoring.

Before paid plans:
- Define included quota and reset timezone.
- Define behavior at quota limit (HTTP 429 with `QUOTA_EXCEEDED`).
- No silent overage.
- Track per-account and per-key counts.
- Add a global circuit breaker.
- Model D1 reads/writes, Worker CPU, storage and any rasterization provider cost.
- Do not add prepaid credits or auto-recharge in P0.

## 8. UI contract

Dashboard pages:
1. Overview: API usage, recent render success/error counts, current quota.
2. API keys: create, copy-once, revoke.
3. Quickstart: cURL and TypeScript examples with placeholder keys.
4. Usage: date range and daily renders.
5. Playground: form with chart type, labels, datasets, theme and size; generated SVG preview and copy/download.

All pages require loading, empty, validation, failure and retry states. The playground MUST not expose a real production API key in shareable URLs or client-side logs.

## 9. Build sequence

1. Create Worker + D1 migrations and test harness.
2. Implement schema validation and normalized chart model.
3. Implement SVG renderer for bar and line.
4. Add pie/doughnut and scatter.
5. Add malicious-input and output-validation tests.
6. Implement API-key generation/hash/revocation.
7. Implement render endpoint and usage ledger.
8. Add dashboard and playground.
9. Add rate limits, quotas, request IDs and redacted logging.
10. Benchmark latency, CPU and output size with worst-case valid input.
11. Decide whether a separate PNG renderer is commercially and technically justified.

## 10. Acceptance tests

- Valid bar/line/pie/scatter request returns valid SVG with correct MIME type.
- Same input and renderer version produce deterministic output.
- Mismatched label/data lengths return 422 with stable error code.
- Unknown keys return 401; revoked keys immediately stop working.
- Raw API key is never retrievable after creation.
- API key never appears in logs or query strings.
- A 64 KiB+ request is rejected before expensive rendering.
- Maximum point/dataset/dimension boundary tests pass.
- Script tags, event attributes, malicious XML and CSS injection strings are escaped or rejected.
- One successful render produces exactly one usage-ledger event, even when client retries with same idempotency key.
- Failed render does not count as successful usage.
- Quota exhaustion returns a documented error and does not start rendering.
- Worker runtime benchmark passes the documented CPU/output budget.

## 11. P1 gates

Do not add async jobs until synchronous rendering proves insufficient. Do not add webhooks until there is an async job resource and signed delivery contract. Do not add PNG/PDF until a target-runtime renderer is benchmarked, isolated and costed. Do not add MCP until the HTTP API is stable and an actual agent integration is requested by users.
