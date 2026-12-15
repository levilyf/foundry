# MiniPage — Product Agent Instructions

Read root `/AGENT.md`, then `PRD.md`, `RESEARCH.md` and `IMPLEMENTATION-HANDOFF.md`.

## Mission
Create a focused, mobile-first public mini-page for one validated professional segment. MiniPage is not a generic Linktree clone.

## P0 invariants
- Founder must select one target segment before vertical-specific templates are built.
- One page per account in P0.
- Store structured content; never accept raw HTML, scripts, arbitrary CSS or iframe embeds.
- Draft content MUST remain private until explicit publish.
- Only HTTPS external links in P0.
- Outbound tracking MUST resolve a stored link ID; never accept arbitrary redirect URLs.
- Owner APIs require server-side object authorization.
- Analytics are aggregate events, not unique humans; no fingerprinting or precise GPS.
- Abuse reporting and operator suspension are launch requirements.
- Export page data as structured JSON.

## Engineering rules
Use fixed templates/theme tokens, semantic HTML and restrictive security headers. Define cache invalidation and stale window for publish/edit/unpublish. Do not add custom domains until DNS ownership and SSL lifecycle are designed.

## Deferred scope
Checkout, email automation, arbitrary embeds, pixels, social scheduling, custom domains, team accounts and multiple pages are not P0.

## Research discipline
Linktree and Beacons prices/features are dated vendor-published observations. They do not prove demand for MiniPage. Validate a specific audience and distribution path first.

## Completion report
Report authorization tests, public/draft separation, URL validation, XSS/open-redirect tests, cache behavior, moderation workflow, analytics semantics and next step.