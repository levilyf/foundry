# MiniPage — Market, Competitor and Product Research

**Checked:** 2026-12-15  
**Status:** Dated desk research; no customer interviews or paid-demand validation.  
**Category:** Hosted mini-site / link-in-bio page builder.

## 1. Executive finding

MiniPage is the most saturated category among the five. A generic "put all your links on one page" product competes with Linktree, Beacons, Carrd, Bio.link, Taplink, Lnk.Bio, solo.to and many more. Several competitors have free plans and broad monetization, analytics, custom-domain and email features.

A generic link-in-bio page is not a defensible product. MiniPage needs a precise job and distribution wedge before implementation.

Recommended hypothesis to test: **MiniPage is a fast, client-ready campaign microsite for independent service providers who need one clear action—not a creator storefront.** The page should prioritize service description, proof, contact/booking link and a small set of calls to action, with no distracting creator monetization stack.

This may still be too broad. Validate whether a specific segment (e.g. tutors, photographers, local service professionals, independent consultants) has a repeated need and can be reached affordably. Do not build all verticals at once.

## 2. Customer and job hypothesis

Candidate segment: independent professionals who share one URL across social profiles, messaging apps, business cards and QR codes.

Job-to-be-done:
"When someone asks what I offer or how to contact me, I need one mobile-friendly page that explains my service and gives them one obvious next step, so I don't have to send multiple links or build a full website."

Trigger:
- New service or offer.
- New social profile or printed QR code.
- A customer asks for portfolio, price guide or contact details.
- A campaign needs a temporary landing page.

Current alternatives:
- Linktree and similar link-in-bio tools.
- Carrd one-page websites.
- Instagram/TikTok profile links.
- Google Business Profile and existing website.
- A PDF brochure or WhatsApp message.
- Doing nothing.

The key discovery question: are users dissatisfied enough with existing free tools to switch, or is this a low-frequency cosmetic problem?

## 3. Competitor evidence

### Linktree

Official source: [Linktree pricing](https://linktr.ee/s/pricing), checked 2026-12-15.

Published US pricing:
- Free: $0, unlimited basic links, email and phone signups.
- Starter: $7/month billed annually or $9 monthly; personalized page, featured links and basic analytics.
- Pro: $14/month annual-billed equivalent or $17 monthly; removes branding, custom designs, sales with 0% Linktree fee and mailing-list integrations.
- Premium: $30/month annual-billed equivalent or $35 monthly; link rules/routing, AI integrations, all-time analytics, export and social scheduling.
- Teams/Enterprise are separately listed from $49/month.

Implication: simple links are free; paid value is customization, analytics, marketing and monetization.

### Beacons

Official source: [Beacons pricing](https://beacons.ai/i/pricing), checked 2026-12-15.

Published offer:
- Free: customizable link-in-bio, media kit, unlimited digital products, analytics and 50 email sends/month; 9% seller fee.
- Creator: $10/month or $8.33/month billed annually; custom domain and advanced SEO, with 9% seller fee.
- Creator Plus: $30/month or $25/month billed annually; removes Beacons branding, adds 0% seller fee and expanded creator/business features.
- Creator Max: $100/month or $83.33/month billed annually.

Implication: Beacons competes as a creator-business platform, not just a link list. Avoid copying its store/email/AI bundle.

### Carrd

Official source: [Carrd Pro](https://carrd.co/pro), checked 2026-12-15. Carrd is a low-cost one-page site builder and an important indirect competitor. Exact current plan entitlements and price must be rechecked directly before final comparison; do not infer from old blog posts.

Implication: if a user wants a customizable single page, they can already use a flexible one-page website builder. MiniPage must be materially faster and more focused for its chosen job.

### Category landscape

An independent comparison checked 22 vendors in October 2026 and reported many free options and paid starting points below or around $10/month. It is useful as a category map, but pricing must be verified against each vendor's own page: [InBio comparison](https://in.bio/compare).

## 4. Product positioning hypothesis

"One polished page that turns a profile visit into a clear next step."

MiniPage should not become:
- A full website builder.
- A digital product store.
- A newsletter platform.
- A social media scheduler.
- A creator CRM.
- A payment processor.

Potential narrow workflows:
- Service profile: who you help, what you offer, work samples, contact/booking CTA.
- Campaign page: one offer, short description, proof, one CTA, expiry/archive.
- Portfolio card: selected work, contact CTA, downloadable profile.

Pick one based on customer discovery. Do not implement all three as equal first-class products.

## 5. MVP recommendation

### P0
- Public page at a MiniPage subdomain with an opaque, non-sequential slug.
- Simple editor for title, short description, avatar/logo, theme and ordered links/buttons.
- One primary CTA with optional secondary links.
- Responsive public page.
- Preview before publish.
- Publish/unpublish.
- Basic aggregate page views and outbound clicks, with privacy disclosure.
- Link validation and safe rendering.
- Export page content as JSON for portability.
- Report-abuse endpoint and operator moderation.
- SEO title/description and social preview metadata.
- Custom page slug availability check.

### P1 after validation
- Custom domains.
- Additional page sections and curated templates.
- Contact form with spam protection.
- Multiple pages per account.
- Team/client workspaces.
- Email capture only after consent and retention requirements are designed.
- A/B testing only if users demonstrate enough traffic and demand.

### Non-goals
- Digital product checkout.
- Course/membership platform.
- Email marketing automation.
- Social scheduling.
- AI content generator.
- Embedded third-party scripts/pixels by default.
- Complex drag-and-drop freeform canvas.

## 6. UX requirements

### Editor
- Left/top navigation: Page, Design, Settings, Analytics.
- Central mobile preview.
- Structured section editor rather than arbitrary canvas.
- Reorder controls with keyboard alternative.
- Save draft and publish actions clearly separated.
- Unsaved-change indicator and recovery behavior.
- Preview mode must not expose unpublished content publicly.

### Public page
- Fast, mobile-first, accessible, readable.
- One primary CTA visually clear without manipulative dark patterns.
- External links clearly identifiable.
- No autoplay media.
- No injected scripts from page owners.
- Accessible labels and visible keyboard focus.
- Respect reduced-motion preferences.

### States
- Draft, published, unpublished, suspended, deleted.
- Page-not-found must not leak whether a private account exists.
- Suspended pages should show a neutral platform notice, not arbitrary owner-supplied HTML.

## 7. Architecture and data safety

Recommended default:
- React/Vite static editor.
- Worker API and public page rendering/lookup.
- D1 for accounts, pages, sections, links, publish state and analytics aggregates.
- Static public page output or carefully cached render path after performance tests.
- R2 only for uploaded avatars/images; keep private until validated and processed.
- No Durable Objects or Queues in P0.

Security requirements:
- Store page content as structured JSON/relational records, never raw executable HTML.
- Escape text and validate URLs server-side.
- Allow only HTTPS external links in P0.
- Do not allow arbitrary embed URLs, iframe HTML or custom scripts.
- Prevent open redirects: outbound click tracking must look up a stored allowlisted destination, not accept arbitrary `?url=`.
- Protect owner edit APIs with object-level authorization.
- Slug generation must be non-enumerable enough to resist bulk guessing; private drafts must not be addressable publicly.
- Rate-limit page creation, link changes and click events.
- Add moderation/report flow before public launch.
- Avoid collecting precise location or fingerprinting visitors.

### Analytics definitions

- `page_view_events`: requests for a published page after documented bot filtering.
- `outbound_click_events`: click-tracking endpoint requests for a stored link.
- Do not call raw events unique visitors.
- Explain analytics collection and retention to page owners.
- Aggregate by UTC day; do not expose visitor-level histories in P0.

## 8. Monetization hypothesis

The category has low-cost and free alternatives. Do not charge merely to add more links.

Potential paid value to test:
- Custom domain.
- Remove MiniPage branding.
- Multiple pages.
- More design templates.
- Downloadable analytics.
- Lead capture only if users explicitly request it and consent/privacy requirements are met.

Do not launch a free plan with unlimited public pages and unbounded analytics. Define quotas for pages, link count, image bytes, event volume and retention. Ensure the free tier can be abused only within a bounded cost.

## 9. Validation plan

Select one candidate segment before landing-page work. Interview 8–12 independent professionals from that segment.

Ask:
- What URL do they currently share?
- What does the visitor need to understand in the first 5 seconds?
- How often do they update the page?
- What action matters: contact, booking, portfolio view, quote request?
- Which current tool do they use and what frustrates them?
- Have they paid for a page builder or domain?
- How do they measure whether the page works?
- What would make switching worth the effort?

Concierge test: manually build a page for 3–5 users and watch them share it. Measure whether it is used, updated and revisited.

Pass signal: users share the page in a real workflow, update it more than once, and demonstrate a reason to pay beyond removing a logo. If they are happy with free Linktree or a simple website, stop or choose a narrower niche.

## 10. Open research

| ID | Question | Priority |
|---|---|---:|
| MP-R01 | Which single professional segment has a distinct unmet page workflow? | P0 |
| MP-R02 | What does Carrd currently include at each plan/price? | P0 |
| MP-R03 | Which page analytics are actually used by target segment? | P0 |
| MP-R04 | What custom-domain setup/SSL lifecycle is simplest on Cloudflare? | P1 |
| MP-R05 | What moderation process is required for public user pages? | P0 |
| MP-R06 | What privacy/legal disclosures apply to analytics and lead forms in target markets? | P0 |
| MP-R07 | Can a page-only MVP acquire users without paid ads? | P0 |

## 11. Implementation decisions for Pi

- MUST choose one validated initial segment before building vertical-specific templates.
- MUST store structured content, not arbitrary HTML/JS.
- MUST enforce server-side URL validation and object authorization.
- MUST separate draft from published state.
- MUST provide public abuse reporting and moderation before public launch.
- MUST use aggregate analytics and clearly define event semantics.
- MUST make page content exportable.
- MUST bound free-tier pages, assets, links, analytics and retention.
- MUST NOT add checkout, email automation, third-party pixels or arbitrary embeds in P0.
- MUST NOT position MiniPage as a generic Linktree clone.
- MUST label segment and willingness-to-pay as unvalidated until real tests are completed.

## 12. Sources

1. Linktree, [Pricing](https://linktr.ee/s/pricing), checked 2026-12-15.
2. Beacons, [Pricing](https://beacons.ai/i/pricing), checked 2026-12-15.
3. Carrd, [Pro plans](https://carrd.co/pro), checked 2026-12-15; plan detail verification remains open.
4. InBio, [Link-in-bio tools comparison](https://in.bio/compare), checked 2026-12-15. Third-party comparison; use as a discovery aid, not primary proof.

