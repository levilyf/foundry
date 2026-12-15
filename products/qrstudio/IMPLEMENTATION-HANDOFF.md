# QRStudio — Implementation Handoff

**Status:** Proposed MVP contract. Customer segment, pricing and dynamic-code continuity policy remain unvalidated.  
**Read with:** `AGENT.md`, `PRD.md`, `RESEARCH.md`, root security/privacy and Cloudflare baseline.

## 1. Product boundary

QRStudio has two distinct products:

- **Static QR:** destination is encoded directly in the QR image. QRStudio does not need to host or redirect it after export.
- **Dynamic QR:** QR image contains an opaque QRStudio URL. The Worker resolves the code to a server-side stored destination.

Do not merge these models in UI or database. Do not suggest a static code can be edited after printing.

P0 supports URL destinations only. Dynamic destination must be HTTPS. No arbitrary destination parameter is accepted by the public redirect route.

## 2. P0 user journeys

### Static generation
1. Visitor enters a URL.
2. Browser validates/normalizes the URL.
3. QR library renders locally.
4. Visitor previews and downloads SVG/PNG.
5. No account or server request is required for generation.

### Dynamic generation
1. User signs in.
2. User enters label and HTTPS destination.
3. Server validates destination and checks account/IP/global limits.
4. Server generates cryptographically random public code.
5. Server stores code and destination.
6. Browser renders QR image for the returned redirect URL.
7. User downloads image and sees current code status.
8. Owner can edit destination without regenerating the QR image.

### Redirect
1. Scanner requests `GET /r/:code`.
2. Worker validates code format and looks up active record using indexed code hash/value.
3. If active, record a bounded scan event best-effort.
4. Return temporary redirect to stored destination.
5. Analytics failure MUST NOT block the redirect.

## 3. API contract

Base: `/api/v1`. Dashboard routes require authenticated session and object-level authorization.

- `POST /codes`: create dynamic code.
- `GET /codes`: list owner's codes with cursor pagination.
- `GET /codes/:id`: get owner-visible code details.
- `PATCH /codes/:id`: update label and/or HTTPS destination.
- `POST /codes/:id/pause`: pause code.
- `POST /codes/:id/resume`: resume code if policy allows.
- `DELETE /codes/:id`: delete/archive according to explicit policy.
- `GET /codes/:id/analytics?from=&to=`: daily scan-event aggregates.
- `GET /export.csv`: export owner code metadata and destinations.
- `POST /public/abuse-reports`: submit report for a public code.
- `GET /r/:code`: public redirect route.

Create request:
```json
{
  "label": "Summer menu",
  "destination_url": "https://example.com/menu"
}
```

Create response:
```json
{
  "id": "code_owner_opaque_id",
  "public_code": "random_opaque_code",
  "redirect_url": "https://q.example/r/random_opaque_code",
  "label": "Summer menu",
  "destination_host": "example.com",
  "status": "active",
  "created_at": "2026-12-15T12:00:00Z"
}
```

Error envelope:
```json
{
  "error": {
    "code": "INVALID_DESTINATION",
    "message": "Enter a valid HTTPS destination.",
    "request_id": "req_opaque"
  }
}
```

Public redirect route MUST NOT accept `?url=`, path-supplied destinations or arbitrary forward targets.

## 4. Data model

### qr_codes
- `id` TEXT primary key; owner-facing opaque identifier.
- `account_id` TEXT not null, indexed.
- `public_code` TEXT unique not null; generated from cryptographic randomness.
- `label` TEXT not null, max 80 chars.
- `destination_url` TEXT not null.
- `destination_host` TEXT not null (derived server-side).
- `status` TEXT CHECK in active/paused/suspended/archived.
- `created_at`, `updated_at`, `last_scanned_at` INTEGER nullable.
- `deleted_at` INTEGER nullable.

### qr_code_audit
- `id` TEXT primary key.
- `code_id` TEXT not null, indexed.
- `actor_type` TEXT CHECK in owner/operator/system.
- `actor_id` TEXT nullable.
- `action` TEXT not null.
- `old_value_hash`, `new_value_hash` TEXT nullable.
- `reason` TEXT nullable.
- `created_at` INTEGER not null.

Avoid retaining old destination URLs in audit history unless the product has a documented support need and retention period. Hash or redact sensitive query parameters.

### qr_scan_daily
- `code_id` TEXT not null.
- `day_utc` TEXT not null.
- `event_count` INTEGER not null.
- Composite primary key `code_id, day_utc`.

P0 stores aggregate counts only. Do not store full IP addresses, precise location or device fingerprints.

## 5. Redirect behavior

- Lookup MUST use an indexed public code.
- Use temporary redirect (302 or 307) so destination edits take effect.
- Set conservative cache headers; document maximum stale behavior.
- Active code redirects to current stored destination.
- Paused code returns a neutral unavailable page/status; do not redirect.
- Suspended code returns a platform-controlled safety notice.
- Archived/deleted/missing code returns a generic not-found response.
- Never reveal account email, internal IDs, analytics or edit history.
- Redirect response MUST not depend on authenticated session.
- Analytics failure MUST not delay or fail the redirect.
- Do not server-fetch the destination to "check if it works"; that would introduce SSRF and availability dependencies.

## 6. Destination validation and abuse

- P0 allows HTTPS only.
- Parse using the platform URL parser.
- Reject malformed URLs, credentials, control characters, unsupported schemes and excessive length.
- Do not use prefix or substring checks.
- Do not resolve/fetch the destination server-side.
- Apply account and IP limits to code creation and destination changes.
- Add public abuse report form with reason categories and bounded text.
- Operator can suspend/restore with reason and audit entry.
- Define response process for phishing reports before public launch.
- Keep an emergency global redirect kill switch available to operators.
- Do not promise that all destination domains are safe.

## 7. Dynamic-code lifecycle decision — BLOCKING

The downgrade, cancellation, quota and account-closure policy is not yet approved.

Possible policies:
- Hard stop at expiry/quota.
- Grace period with read-only restrictions.
- Existing redirects continue to last saved destination while editing/analytics are restricted.

Pi MUST NOT implement a lifecycle deactivation rule until the founder approves exact behavior. Do not promise perpetual redirects without a funded cost and abuse model.

Before billing:
- Define behavior after cancellation.
- Define scan quota behavior.
- Define free redirect allowance after downgrade.
- Define account deletion and orphan-code behavior.
- Define user notices and grace period.
- Measure cost per 1k/10k/100k redirects.

## 8. Analytics

- `scan_event` is a redirect request, not a unique person.
- `daily_scans` aggregates accepted redirect events by UTC day.
- `last_scanned_at` is last accepted event time.
- Automated previews and scanners may inflate counts.
- No "unique visitors" label in P0.
- No GPS, fingerprinting or visitor-level dashboard.
- Analytics writes are best-effort and must not block redirect.
- If analytics is queued later, redirect is returned before queue work; queue consumer is idempotent.

## 9. UI contract

### Static generator
URL input, QR preview, SVG/PNG download, static/dynamic distinction, explanation that static destination cannot be edited later.

### Dynamic dashboard
- List: label, destination host, state, created date, last scan.
- Empty state explains static vs dynamic.
- Create form: label + HTTPS URL.
- Detail: QR preview/download, public URL, current destination, status.
- Edit destination with confirmation and audit history.
- Pause/resume/delete with explicit confirmation.
- Analytics: total scan events and daily trend.
- Export CSV.

### Required states
Loading, empty, validation error, network error, active, paused, suspended, archived, quota-limited, no analytics and export failure.

## 10. Build sequence

1. Implement static browser-side QR generator and export.
2. Create Worker + D1 migration for dynamic codes.
3. Implement HTTPS destination validation and secure code generation.
4. Implement create/list/detail/update endpoints with authorization.
5. Implement redirect endpoint and cache behavior.
6. Add pause/archive state handling.
7. Add best-effort aggregate analytics.
8. Add CSV export and dashboard.
9. Add abuse reports, operator suspension and audit log.
10. Benchmark redirect latency and cost.
11. Complete lifecycle policy and privacy review before billing/public launch.

## 11. Acceptance tests

- Static QR generation works offline after app load and makes no generation API call.
- Static QR decodes to the original normalized destination.
- Dynamic code is cryptographically random and not sequential.
- Public redirect resolves only stored destination; `?url=` is ignored/rejected.
- Owner A cannot read/update Owner B's code.
- Editing destination changes redirect target within documented cache window.
- Analytics failure does not change redirect result.
- Paused/suspended/deleted/missing codes return defined behavior.
- HTTP, javascript scheme, credential-bearing and malformed destinations are rejected.
- Public code cannot reveal owner or analytics metadata.
- Duplicate abuse reports are rate-limited.
- Operator suspension creates an audit entry.
- CSV export contains only the authenticated owner's data.
- Lifecycle policy tests remain blocked until policy is explicitly approved.

## 12. P1 gates

Bulk import, campaign folders, custom domains, advanced geo/device analytics, scheduled redirects and team seats require demonstrated customer demand and separate privacy/security/cost decisions.
