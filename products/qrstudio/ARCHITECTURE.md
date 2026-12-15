# QRStudio — Architecture

## Boundaries
This product owns its frontend, API, database, deployment, secrets, domain logic and customer support. Do not couple it to another Foundry product's runtime or database.

## MVP design
Use a small frontend and a server-side API. Choose the least complex rendering/processing path that meets quality and security requirements. Use Cloudflare services only after verifying current compatibility and limits.

## Data model sketch
users; qr_codes(id, owner_id, type, payload_or_slug, destination_url, created_at, updated_at, status); scan_events or daily_aggregates with minimal fields; domains if introduced later.

Treat this as a starting sketch, not a final migration. Define indexes, constraints, deletion behavior and retention before production.

## Reliability
- Structured logs with request/job IDs.
- Explicit timeouts and bounded retries.
- Idempotency for retried mutations and external callbacks.
- Rate limits on public and expensive endpoints.
- Health checks and a documented incident path.

## Security
Follow root security policy. Add product-specific abuse controls before public launch.
