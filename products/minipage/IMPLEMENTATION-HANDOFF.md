# MiniPage — Implementation Handoff

**Status:** Proposed implementation contract; target segment is not yet selected.  
**Critical gate:** Do not build a generic creator link-in-bio platform. Founder must choose one initial segment after discovery.

## 1. P0 scope

A hosted, structured mini-page for one validated professional segment. A page has a title, short description, optional avatar, one primary CTA and an ordered set of secondary links. No arbitrary HTML, custom JavaScript, checkout, email automation or third-party tracking pixels.

P0 allows one published page per account. Public URLs use `https://<platform-domain>/<slug>`. Slugs are non-sequential and collision-checked. Custom domains are P1.

## 2. User journey

1. Owner creates account and starts a page draft.
2. Owner chooses a template for the validated segment.
3. Owner edits profile, description, primary CTA and secondary links.
4. Editor shows a mobile preview.
5. Owner previews unpublished state through an authenticated preview token.
6. Owner publishes; server validates all fields and slug.
7. Public visitor opens page and follows a stored destination.
8. Owner sees aggregate page-view and outbound-click counts.
9. Owner can unpublish, edit or export structured page data.

Draft content MUST never be exposed by public slug lookup.

## 3. Data model

### pages
- `id` TEXT primary key (opaque random).
- `account_id` TEXT unique not null (P0 one page/account).
- `slug` TEXT unique not null, normalized lowercase.
- `status` TEXT CHECK in draft/published/unpublished/suspended/deleted.
- `title` TEXT not null, max 80 chars.
- `description` TEXT nullable, max 280 chars.
- `avatar_object_key` TEXT nullable.
- `theme_id` TEXT not null, allowlisted.
- `primary_cta_label` TEXT nullable, max 40 chars.
- `primary_cta_url` TEXT nullable.
- `seo_title` TEXT nullable, max 60 chars.
- `seo_description` TEXT nullable, max 160 chars.
- `created_at`, `updated_at`, `published_at` INTEGER.

### page_links
- `id` TEXT primary key.
- `page_id` TEXT not null, indexed.
- `position` INTEGER not null.
- `label` TEXT not null, max 50 chars.
- `destination_url` TEXT not null.
- `is_enabled` INTEGER not null.
- Unique constraint on `page_id, position`.

### page_events_daily
- `page_id` TEXT not null.
- `day_utc` TEXT not null.
- `event_type` TEXT CHECK in page_view/outbound_click.
- `link_id` TEXT nullable.
- `count` INTEGER not null.
- Composite primary key on `page_id, day_utc, event_type, link_id`.

Do not store visitor-level event histories in P0. Do not persist full IP addresses or device fingerprints.

## 4. API contract

Base: `/api/v1`. All owner routes require authenticated session and object-level authorization.

- `POST /pages`: create draft; enforce one page/account.
- `GET /pages/me`: get owner's page and links.
- `PATCH /pages/me`: update structured page fields.
- `PUT /pages/me/links`: replace ordered link list atomically.
- `POST /pages/me/publish`: validate slug/content and publish.
- `POST /pages/me/unpublish`: make public route unavailable.
- `GET /pages/me/analytics?from=&to=`: aggregate daily counts.
- `GET /pages/me/export`: export JSON document.
- `GET /public/pages/:slug`: return only published public-safe page data.
- `POST /public/pages/:slug/click/:link_id`: record click for stored link and redirect to stored destination.
- `POST /public/abuse-reports`: report public page.

Outbound click endpoint MUST look up `link_id` belonging to the published page. It MUST NOT accept a caller-supplied destination URL.

Error envelope:
```json
{
  "error": {
    "code": "SLUG_UNAVAILABLE",
    "message": "Choose another page address.",
    "request_id": "req_opaque"
  }
}
```

## 5. Validation and URL rules

- P0 permits HTTPS destinations only.
- Parse with the platform URL parser.
- Reject credentials, control characters, malformed hosts, unsupported schemes and excessively long URLs.
- Normalize hostnames; preserve valid path/query semantics.
- No raw HTML, Markdown-to-HTML injection, iframe, script, CSS or arbitrary embed fields.
- Escape all user text in rendered HTML.
- Use a fixed theme registry; do not accept arbitrary CSS.
- Reserve platform paths and blocked slugs.
- Slug changes should be explicit and warn that existing links may stop working; redirects from old slugs are a future decision.

## 6. Public page rendering

- Mobile-first and fast.
- Render semantic HTML with server-controlled structure.
- Use a safe allowlist of fonts, colors and layout tokens.
- Set security headers and a restrictive Content Security Policy.
- External links use safe `rel` attributes and clearly indicate they leave the page.
- Do not auto-play media.
- Respect reduced-motion and contrast.
- Public page response must not include owner email, internal account ID, draft fields or moderation notes.

Cache only published page data. Publishing/unpublishing and edits must invalidate or version cached content. Define and test a maximum stale window; never claim instant update if edge cache can serve stale content.

## 7. Analytics semantics

- `page_view`: accepted request for a published page after basic bot/noise filtering.
- `outbound_click`: request to the tracked link endpoint.
- Counts are events, not unique humans.
- P0 reports daily aggregates in UTC.
- No precise geolocation, fingerprinting or visitor-level trails.
- Explain analytics collection and retention in the owner UI and privacy notice.
- Analytics write failure must not break public page rendering or redirect.

## 8. Abuse and moderation

Public pages can be used for phishing, spam, impersonation and deceptive redirects.

P0 requirements:
- Public report endpoint with reason categories and bounded free text.
- Rate limits per IP/page.
- Operator moderation view with suspend/restore and recorded reason.
- Audit history for moderation actions.
- Abuse response process documented before launch.
- Automated checks for unsafe URL schemes and known malicious destinations may be added, but must not replace human escalation.
- No user-provided scripts or arbitrary embeds.
- Page creation and publishing limits.
- Suspended page response must not render owner content.

## 9. UI screens

### Editor
- Page identity: title, description, avatar.
- Primary action: label + destination.
- Secondary links: ordered list, add/edit/remove/reorder.
- Design: fixed templates and theme tokens.
- SEO: title/description.
- Preview: mobile viewport and public preview.
- Publish panel: slug, validation and visibility.
- Analytics: daily views/clicks.

### Public page
- Profile identity and description.
- One prominent primary CTA.
- Secondary links.
- Optional small footer attribution.
- No distracting popups or forced email capture.

Required states: draft, published, unpublished, suspended, deleted; empty editor, validation failure, save failure, slug conflict, analytics empty, loading and network retry.

## 10. Build sequence

1. Choose segment and page template based on interviews.
2. Create Worker, D1 schema and migrations.
3. Implement account/session auth and owner authorization.
4. Implement draft CRUD and link validation.
5. Implement editor and mobile preview.
6. Implement publish/unpublish and public rendering.
7. Add outbound click tracking and daily aggregates.
8. Add abuse reports and moderation controls.
9. Add JSON export, security headers and cache invalidation.
10. Run accessibility, security and mobile performance tests.
11. Deploy preview with isolated database before production.

## 11. Acceptance tests

- Owner A cannot read/update Owner B's page by changing IDs.
- Draft page is not available through public slug endpoint.
- Unpublished/suspended page does not reveal owner content.
- Script/HTML payloads render as text or are rejected; never execute.
- `javascript:`, credential-bearing URLs and malformed URLs are rejected.
- Click endpoint ignores caller-supplied destination and redirects only to stored link.
- Reordering links persists stable order.
- Publish collision returns stable `SLUG_UNAVAILABLE`.
- Cache invalidation meets documented stale-window target.
- Analytics failure does not break public page or click redirect.
- Report abuse is rate-limited and creates an operator-visible case.
- Export contains user-owned structured content only, no internal moderation fields.

## 12. P1 gates

Custom domains require domain verification, ownership proof, DNS/SSL lifecycle and safe domain removal. Contact forms require spam controls, consent, retention and deletion policy. Multiple pages, teams, email capture, pixels and custom scripts are not P1 by default; each requires user evidence and a separate privacy/abuse review.
