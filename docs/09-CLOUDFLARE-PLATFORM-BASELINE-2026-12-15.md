# Cloudflare Platform Baseline — 2026-12-15

**Purpose:** A dated engineering snapshot for Foundry's default hosting direction.  
**Status:** Research baseline, not a permanent guarantee. Recheck the linked official pages before implementation and launch.  
**Scope:** Workers, D1, R2, Queues and Pages/Workers static assets. This is not a complete Cloudflare account or product capability audit.

## 1. Executive decision

Foundry MAY use Cloudflare as the default deployment platform for small, independently deployed SaaS products, subject to product-specific workload checks.

Recommended default shape:

- Static frontend assets served from the edge without invoking a Worker for every asset.
- One product-specific Worker API for dynamic requests.
- One product-specific D1 database for relational state.
- R2 only where a product needs binary/object storage.
- Queues only for asynchronous work that needs durable delivery and retry.
- Durable Objects only when a product needs coordinated, strongly consistent per-entity state or long-lived connections.
- Separate product environments, bindings, secrets, databases and buckets. Do not combine customer data across products.

This architecture is intentionally conservative. It avoids adding infrastructure merely because the platform offers it.

## 2. Verified platform facts from official documentation

Checked 2026-12-15. Values below are a snapshot and can change.

### 2.1 Workers limits

Official source: [Workers limits](https://developers.cloudflare.com/workers/platform/limits/) (page showed last updated 2026-11-25 when checked).

| Limit | Workers Free | Workers Paid |
|---|---:|---:|
| Requests | 100,000/day | No fixed request-count limit listed |
| CPU time | 10 ms | Up to 5 minutes |
| Memory | 128 MB | 128 MB |
| Subrequests per invocation | 50 | 10,000 |
| Simultaneous outgoing connections/request | 6 | 6 |
| Environment variables per Worker | 64 | 128 |
| Environment variable size | 5 KB | 5 KB |
| Worker bundle size | 64 MiB | 64 MiB |

Additional documented request constraints:
- URL size: 16 KB.
- Total request-header size: 128 KB.
- Total response-header size: 128 KB.
- Incoming request-body limits depend on the zone plan; the page listed 100 MB for Free and Pro, 200 MB for Business, and up to 5 GB for Enterprise.
- A Worker does not behave like a conventional always-on Node process. Design bounded request work and use platform-native async primitives for work that must persist beyond the request.

**Implementation consequences**
- Do not run CPU-heavy image generation, large chart rendering or long-running transformations inside a low-tier request handler without measuring CPU and memory.
- Enforce request-body limits in application code even when the platform permits larger payloads.
- Avoid unbounded loops, unbounded fan-out and large in-memory buffers.
- Treat the six simultaneous outgoing connections limit as a real design constraint unless the current docs say otherwise.
- Set account spending limits and product-level quotas before enabling variable-cost features.

### 2.2 D1 pricing and allowances

Official source: [D1 pricing](https://developers.cloudflare.com/d1/platform/pricing/) (page showed last updated 2026-10-30 when checked).

| Metric | Workers Free | Workers Paid |
|---|---:|---:|
| Rows read | 5 million/day | First 25 billion/month included, then $0.001 per million rows |
| Rows written | 100,000/day | First 50 million/month included, then $1.00 per million rows |
| Storage | 5 GB total | First 5 GB included, then $0.75/GB-month |
| Databases | 10 | First 100,000 included; additional databases $0.10/month |

D1 pricing is usage-based around rows read/written and storage; the page describes scale-to-zero rather than billing idle compute capacity.

**Implementation consequences**
- Use prepared statements.
- Select only required columns; avoid `SELECT *` in hot paths.
- Add indexes for actual query patterns and verify them with representative data.
- Bound list queries with pagination and explicit maximum page sizes.
- Avoid accidental full-table scans and N+1 query patterns.
- Track rows read/written for analytics-heavy endpoints.
- A product's D1 database should contain relational metadata, not large binary blobs.

### 2.3 R2 pricing and behavior

Official source: [R2 pricing](https://developers.cloudflare.com/r2/pricing/) (page showed last updated 2026-12-08 when checked).

The official page listed:
- Standard storage: $0.015/GB-month for existing subscriptions until the announced transition; $0.0185/GB-month for new pay-as-you-go subscriptions from 2027-01-01, with existing pay-as-you-go subscriptions moving to $0.0185 on 2027-03-15.
- Infrequent Access storage: $0.01/GB-month.
- Standard Class A operations: $4.50 per million.
- Standard Class B operations: $0.36 per million.
- Infrequent Access Class A: $9.00 per million.
- Infrequent Access Class B: $0.90 per million.
- Infrequent Access retrieval: $0.01/GB.
- Internet egress: free.
- Free allowance listed: 10 GB-month storage, 1 million Class A operations/month and 10 million Class B operations/month.

Official source: [R2 limits](https://developers.cloudflare.com/r2/platform/limits/) (checked 2026-12-15).
- Maximum object size: 5 TiB.
- Single-part upload maximum: 5 GiB.
- Multipart upload maximum: 4.995 TiB.
- Maximum parts: 10,000.
- Object key length: 1,024 bytes.
- Metadata size: 8,192 bytes.
- Default bucket-management operation rate: 50/second per bucket.
- Default concurrent writes to the same object key: 1/second.

**Implementation consequences**
- Store only required object metadata in D1; store the bytes in R2.
- Use opaque, server-generated object keys. Never trust a user-supplied path as an object key.
- Keep private objects private and issue short-lived authorized access paths when needed.
- Apply upload size, content-type and content validation before accepting data.
- Avoid repeated writes to the same key; prefer immutable/versioned object keys for generated outputs.
- Model object deletion and orphan cleanup explicitly.
- Include operation counts, storage retention and regeneration costs in product economics; free egress does not mean storage and operations are free.

### 2.4 Queues limits and pricing

Official sources: [Queues limits](https://developers.cloudflare.com/queues/platform/limits/) and [Queues pricing](https://developers.cloudflare.com/queues/platform/pricing/) (both showed last updated 2026-10-30 when checked).

Documented limits include:
- Message size: 128 KB.
- Maximum batch size: 100 messages.
- Maximum `sendBatch` count: 100 messages or 256 KB total.
- Message retries: up to 100.
- Maximum queue backlog: 25 GB.
- Consumer wall-clock duration: 15 minutes.
- Consumer CPU time: configurable up to 5 minutes.
- Free-plan message retention: 24 hours and not configurable.
- Paid-plan retention: default 4 days, configurable up to 14 days.
- Queue throughput: documented at 5,000 messages/second per queue.

Pricing page listed:
- Free: 10,000 operations/day.
- Paid: 1 million operations/month included, then $0.40 per million operations.
- Each message normally incurs write, read and delete operations; retries add read operations.
- Additional queues above the included allocation are separately charged.

**Implementation consequences**
- Queue messages carry identifiers and small metadata, not uploaded files or large generated outputs.
- Consumers MUST be idempotent. Duplicate delivery is expected to be possible.
- Define retryable versus permanent errors.
- Configure a dead-letter strategy and an operator-visible way to inspect failed jobs.
- Persist job state in the product database; a queue message alone is not the source of truth.
- Design for expiry and delayed processing, especially on Free retention.
- Estimate cost from write + read + delete + retries, not just enqueue count.

### 2.5 Pages and static assets

Official sources: [Pages Functions pricing](https://developers.cloudflare.com/pages/functions/pricing/) and [Pages limits](https://developers.cloudflare.com/pages/platform/limits/) (checked 2026-12-15).

The Pages Functions pricing page states that Function requests are billed as Workers requests, while static asset requests are free and unlimited on the listed plans when the request is served as a static asset without invoking a Function.

The Pages limits page listed:
- Builds: 500/month on Free, 5,000/month on Pro and 20,000/month on Business.
- Concurrent builds: 1 on Free, 5 on Pro and 20 on Business.
- Build timeout: 20 minutes.

**Implementation consequences**
- Route API paths to the Worker and let static assets use the static asset path.
- Avoid middleware or catch-all routing that accidentally invokes a Function for every static file.
- Keep build output deterministic and test the production build locally.
- Do not confuse static asset delivery with server-side function execution or assume all requests are free.

## 3. Product workload implications

| Product | Likely Cloudflare fit | Important constraint / design question |
|---|---|---|
| QRStudio | Strong: static frontend, Worker redirect/API, D1 metadata, optional analytics queue | Redirect path must be fast and reliable; analytics must not block redirect; prevent abuse and unsafe destinations |
| ChartShot | Conditional: Worker API + D1 usage metadata; rendering may need a dedicated compatible renderer | Confirm runtime compatibility, CPU/memory and font support before choosing a renderer; never assume a browser binary can run in Workers |
| Shotify | Strong for browser-local editing/export; R2 optional for saved projects | Prefer client-side image processing to avoid upload/storage costs and privacy burden |
| MiniPage | Strong: static frontend, Worker API, D1 content, edge caching | Public content sanitization, slug enumeration, custom-domain routing and abuse response |
| PicForge | Conditional: Worker control plane + D1 job ledger + Queue + R2 outputs | Inference should be provider-side; enforce spend caps, idempotency, moderation and cost accounting before accepting jobs |

## 4. Required implementation patterns

### 4.1 Product isolation

Each product MUST own:
- Its own Worker/service deployment.
- Its own D1 database and migrations.
- Its own R2 bucket or explicit isolated key namespace if a documented exception is approved.
- Its own secrets and environment bindings.
- Its own quotas, logs, alerts and deployment rollback plan.

Do not share customer tables or auth state across products by default.

### 4.2 Environment model

At minimum define:
- `local`: local development with non-production data.
- `preview`: test deployment with isolated resources and test credentials.
- `production`: real users and production resources.

Never point preview deployments at production databases or buckets by default. Document any intentional shared resource and its blast radius.

### 4.3 Cost controls

Every product with variable or abuse-amplifiable costs MUST define:
- Per-account and per-IP limits.
- Maximum request size and processing duration.
- Daily/monthly usage caps.
- Provider timeout and retry ceilings.
- A global kill switch for expensive functionality.
- Alerts at defined spend thresholds.
- A user-visible quota/limit response.
- A tested behavior when the quota or spend cap is reached.

### 4.4 Observability

Every API request should have a request/correlation ID. Logs should record:
- Product and environment.
- Route/operation name.
- Request ID.
- Outcome and normalized error code.
- Duration and resource usage where available.
- Safe account/job identifier where appropriate.

Logs MUST NOT include credentials, full private content, raw prompts or uploaded files by default.

## 5. Open research required before launch

The snapshot above does not settle:
- Current account-specific entitlements and billing settings.
- Whether a selected renderer, image library, SDK or runtime dependency is compatible with Workers.
- Current limits for every Cloudflare feature not listed here.
- Data residency, contractual, privacy or legal requirements for the target market.
- Whether a specific feature is permitted under the provider's current terms.

The implementation agent MUST verify the exact feature and plan it will use before relying on it. If it has no online access, mark the item unverified and avoid a launch-blocking dependency until research is supplied.

## 6. Sources

All links below are official Cloudflare documentation. Checked 2026-12-15 unless a specific page update date is stated above.

1. [Workers limits](https://developers.cloudflare.com/workers/platform/limits/)
2. [D1 pricing](https://developers.cloudflare.com/d1/platform/pricing/)
3. [R2 pricing](https://developers.cloudflare.com/r2/pricing/)
4. [R2 limits](https://developers.cloudflare.com/r2/platform/limits/)
5. [Queues limits](https://developers.cloudflare.com/queues/platform/limits/)
6. [Queues pricing](https://developers.cloudflare.com/queues/platform/pricing/)
7. [Pages Functions pricing](https://developers.cloudflare.com/pages/functions/pricing/)
8. [Pages limits](https://developers.cloudflare.com/pages/platform/limits/)

**Recheck before build:** pricing, plan entitlements and hard limits are external facts and can change. Do not copy these numbers into product UI or billing logic without a fresh verification.
