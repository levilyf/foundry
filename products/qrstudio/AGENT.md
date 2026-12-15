# QRStudio — Product Agent Instructions

Read the root `/AGENT.md` first. This file narrows the portfolio rules for QRStudio.

## Required reading
Before implementation, read:
1. `PRD.md`
2. `RESEARCH.md`
3. `ARCHITECTURE.md`
4. `API.md`
5. `BUILD-PLAN.md`
6. `TEST-PLAN.md`
7. Relevant security/privacy and Cloudflare baseline docs linked from the root instructions.

If the documents disagree, follow the root source-of-truth hierarchy and report the conflict. Do not infer missing product decisions.

## Product mission
Help operators manage printed QR campaigns reliably: create a QR, know where it points, correct a destination without reprinting, and understand the code's lifecycle.

This positioning is a hypothesis. The initial segment (print shops/freelance marketers/small agencies) has not been validated by customer interviews.

## Product boundaries
- Static QR generation is a no-account, browser-side capability where practical.
- Dynamic QR codes are separate managed redirect resources.
- The public redirect endpoint resolves an opaque code to server-side state; it is not a generic URL-forwarding endpoint.
- Scan-event counts are not equivalent to unique human visitors.
- Do not add forms, digital business cards, ticketing, payments, GPS tracking, retargeting, AI QR art or agency white-label features to P0.

## Non-negotiable lifecycle and security rules
- Never disable dynamic codes on downgrade, expiry or quota exhaustion unless the founder has explicitly approved the exact policy.
- Do not promise perpetual dynamic redirects until the cost model and lifecycle policy are approved.
- Analytics failure must never block a valid redirect.
- Use cryptographically random public codes, not sequential IDs.
- Validate destinations with a standards-compliant URL parser. P0 permits HTTPS only.
- Never fetch a submitted destination from the Worker.
- Add rate limits, abuse reporting, suspension and an audit trail before public launch.
- Do not expose precise GPS or device fingerprinting in P0.
- Do not claim raw redirect events are unique human scans.

## Implementation discipline
- Build one vertical slice at a time.
- Prefer client-side QR image generation; do not add an external QR rendering API.
- Do not add R2, Queues or Durable Objects to P0 without measured justification and an ADR.
- Keep product data isolated in its own D1 database.
- Keep redirect resolution independent from authenticated dashboard routes.
- Test destination edits, paused/deleted/suspended states, cache behavior and analytics failure.

## Research discipline
`RESEARCH.md` is an initial dated evidence snapshot, not proof of demand. It includes competitor observations, security constraints, a positioning hypothesis and open research questions. Do not convert assumptions into product claims. If new evidence changes a decision, update the research note and add an ADR.

## Completion report
Report:
- Exact files changed.
- User-visible behavior implemented.
- Tests and commands actually run.
- Redirect, abuse and privacy behavior verified.
- Remaining unverified facts and product decisions.
- Next smallest step.
