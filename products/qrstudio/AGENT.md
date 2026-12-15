# QRStudio — Product Agent Instructions

Read root `/AGENT.md` first, then `PRD.md`, `RESEARCH.md` and `IMPLEMENTATION-HANDOFF.md`, plus the relevant security/privacy and Cloudflare docs.

## Mission
Help operators manage printed QR campaigns reliably: create a QR, know where it points, correct a destination without reprinting, and understand the code's lifecycle. The target segment and willingness to pay remain unvalidated.

## Product boundaries
- Static QR is generated client-side and encodes the destination directly.
- Dynamic QR encodes an opaque QRStudio redirect URL resolved to server-side stored state.
- P0 supports HTTPS URL destinations only.
- Scan events are not unique human visitors.
- Do not add forms, digital business cards, ticketing, payment QR products, menu builder, GPS tracking, retargeting or AI QR art to P0.

## Non-negotiable lifecycle and security rules
- Never disable dynamic codes on downgrade, expiry or quota exhaustion until the founder approves the exact policy.
- Do not promise perpetual dynamic redirects before cost and abuse modelling.
- Analytics failure must never block a valid redirect.
- Use cryptographically random public codes, not sequential IDs.
- Validate destinations with a standards-compliant URL parser; HTTPS only in P0.
- Never fetch a submitted destination from the Worker.
- Public redirect endpoint accepts only an opaque code, never arbitrary destination input.
- Add rate limits, abuse reporting, operator suspension and audit history before public launch.
- Do not expose precise GPS or device fingerprinting in P0.

## Implementation discipline
- Prefer client-side QR image generation; do not add an external QR rendering API.
- Avoid R2, Queues and Durable Objects in P0 unless measured requirements justify them and an ADR records the decision.
- Keep product data isolated in its own D1 database.
- Keep public redirect resolution independent from authenticated dashboard routes.
- Test destination edits, paused/deleted/suspended states, cache behavior and analytics failure.

## Research discipline
`RESEARCH.md` is a dated evidence snapshot, not proof of demand. It includes competitor observations, a positioning hypothesis and open questions. If evidence changes a decision, update research and add an ADR.

## Completion report
Report exact files changed, behavior implemented, tests actually run, redirect/abuse/privacy behavior verified, unresolved product decisions and next step.
