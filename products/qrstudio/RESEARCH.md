# QRStudio — Market, Competitor and Product Research

**Research snapshot:** 2026-12-15  
**Status:** Initial desk research; not customer validation.  
**Research owner:** Foundry research assistant.  
**Implementation owner:** Pi.  
**Decision status:** Directional recommendation only. Do not treat pricing or target segment as validated.

## 1. Executive finding

QRStudio should NOT launch as another generic "make a QR code" website. Static QR generation is commoditized, and established platforms already bundle dynamic destinations, analytics, bulk tools, branded codes, integrations and AI/MCP access.

The clearest product tension visible in the competitor evidence is **continuity and trust**:

- Static QR codes are generally permanent because the destination is embedded in the code.
- Dynamic QR codes depend on a provider's redirect infrastructure and account/plan rules.
- At least one established competitor explicitly documents that dynamic codes can stop working when a trial ends or a subscription is not renewed; another documents scan caps that pause codes after the cap is reached.
- A QR code printed on packaging, signage or a menu can remain in circulation long after the owner stops actively managing the account.

**Recommended hypothesis to test:** QRStudio is the QR manager that makes the lifecycle and failure behavior of printed QR codes clear and predictable. Static codes remain portable. Dynamic codes have transparent quotas, visible status, exportable destinations and a clearly documented downgrade/expiry policy. The product should avoid surprising customers by silently disabling printed campaigns.

This is a product hypothesis derived from competitor policy evidence—not proof that customers will pay for it.

## 2. Customer and job hypothesis

### Initial segment to investigate

**Independent marketing/print service providers who create and maintain QR codes for several small-business clients.**

Why this segment is worth testing:
- One operator may manage multiple businesses and campaigns, creating repeat use rather than one-off QR creation.
- A wrong destination or disabled printed code can create a client-support problem.
- Organizing codes by client, campaign and placement is more valuable to this segment than a one-time QR image download.
- The segment is reachable through local print shops, freelance marketers, small agencies and business communities.

This is a **hypothesis**, not a measured segment. Do not build team roles, agency billing or white-label features until interviews show these are paid needs.

### Job-to-be-done

"When I create QR codes for multiple client campaigns, I need to know which printed code points where, whether it is still working, and what happens if a plan or quota changes, so I can avoid embarrassing client failures and maintain campaigns without reprinting."

### Pain events to test

1. A client changes a menu, booking page, event page or offer after materials have been printed.
2. A QR destination is wrong and must be fixed without reprinting.
3. A campaign is paused or a scan quota is reached.
4. The operator cannot remember which code is printed at which location.
5. A customer asks for scan results and the operator cannot provide a clear report.
6. The operator changes QR vendor and fears existing printed codes will stop working.

### Current alternatives

- Free static QR generators for permanent URLs/text.
- Dynamic QR SaaS platforms for editable destinations and analytics.
- URL shorteners or campaign links.
- Manual spreadsheets naming each QR code and its destination.
- Website analytics with UTM parameters, where scan-level reporting is not required.

Doing nothing or using static codes may be the best alternative for a user who rarely changes destinations. QRStudio must not force dynamic codes where a static code is sufficient.

## 3. Competitor evidence

The following are observations from current official vendor pages checked 2026-12-15. Prices are vendor-published USD/INR values and may change. Annual-equivalent pricing is explicitly labeled.

### 3.1 Uniqode

Sources:
- [Official pricing](https://www.uniqode.com/pricing)
- [Plans and pricing help article](https://docs.uniqode.com/en/articles/17025518-plans-and-pricing-for-qr-codes)
- [Create your first QR code](https://docs.uniqode.com/en/articles/2833359-create-your-first-qr-code-on-uniqode)
- [QR analytics overview](https://www.uniqode.com/qr-code-tracking)

Observed offer:
- Static QR codes are free, do not expire, cannot be edited after creation and do not include scan analytics.
- Dynamic QR codes allow destination editing and scan analytics.
- Dynamic codes require an active subscription after trial; the help article says they stop working when the trial ends unless a subscription is purchased.
- Public annual-billed plan prices shown: Essential $9/month, Core $49/month, Plus $99/month; Business+ is custom.
- Published allowances shown on the pricing page: 15 / 250 / 500 dynamic QR codes and 50,000 / 1,000,000 / 2,000,000 annual scans for Essential / Core / Plus.
- Analytics retention shown as 60 / 90 / 180 days on the current pricing material.
- Higher plans add more advanced analytics, users, integrations and custom-domain options.

Interpretation:
- Uniqode competes on a broader marketing/enterprise QR suite, not just QR generation.
- A low-end plan already starts at a non-trivial annual commitment for a small operator.
- Dynamic-code continuity is tied to subscription status, so a customer must understand the consequence before printing.

### 3.2 QRCodeChimp

Sources:
- [Official pricing](https://www.qrcodechimp.com/pricing)
- [Static/dynamic validity explanation](https://help.qrcodechimp.com/article/20-what-is-the-validity-of-my-qr-code-for-free-or-paid-plan)
- [Paid subscription feature summary](https://help.qrcodechimp.com/article/309-what-features-do-i-get-with-a-paid-subscription)

Observed offer:
- Free plan: unlimited static QR codes.
- Free plan: up to 10 dynamic QR codes, with a combined 1,000 scans/month according to the pricing page.
- Pricing page displayed USD $9.99/month on monthly billing or $6.99/month equivalent when billed yearly for Starter; INR ₹1,132/month or ₹792/month equivalent when billed yearly. Taxes may apply.
- Paid plans scale dynamic QR allowances substantially; the pricing page showed Starter 50, Pro 300 and Ultima 900 dynamic codes.
- Paid plans add analytics, bulk upload/export, white-labeling, forms, business cards, subaccounts and integrations.
- The validity help article says static codes remain valid, while dynamic codes on paid plans remain active while the subscription is renewed; after downgrade, dynamic codes other than the last 10 may be deactivated.

Interpretation:
- QRCodeChimp offers a substantial free starting point and a broad feature bundle.
- Competing directly on "more QR codes for less money" is unlikely to be a durable advantage.
- Dynamic-code deactivation on downgrade is a meaningful lifecycle issue for customers with printed material.

### 3.3 Comparison summary

| Dimension | Uniqode | QRCodeChimp | QRStudio implication |
|---|---|---|---|
| Static codes | Free; permanent; no analytics | Free; unlimited | Static generation cannot be the paid differentiator |
| Dynamic codes | Paid after trial; editable; analytics | Free allowance plus paid tiers | Basic dynamic redirects are established category behavior |
| Free dynamic allowance | Trial-based in cited help material | 10 codes / 1,000 scans monthly on listed free tier | Need a clear and sustainable free policy |
| Paid entry | $9/month equivalent, annual billing | $6.99/month equivalent annual or $9.99 monthly, listed Starter | Price competition alone is weak |
| Downgrade continuity | Trial dynamic codes stop without paid subscription | Most dynamic codes may be deactivated after downgrade | Continuity and explicit lifecycle rules are potential differentiators |
| Advanced features | Analytics, integrations, API, teams, custom domain | Analytics, bulk, white label, forms, business cards, subaccounts | Avoid feature-bundle competition in MVP |

**Important limitation:** This is a two-vendor snapshot, not an exhaustive competitor map. QR TIGER, Bitly, Flowcode, Adobe Express and other relevant alternatives still require separate verification before final positioning.

## 4. Product recommendation

### Positioning hypothesis

"QR codes for real-world campaigns—with clear control over where every printed code sends people."

Do not claim "never expires" for a dynamic code unless the service has a funded, operationally credible policy that can honor that promise.

### Differentiation to test

1. **Honest lifecycle:** before a user downloads a dynamic QR, clearly show what happens on free-plan limits, cancellation, downgrade and account closure.
2. **Predictable continuity:** define a grace/downgrade policy that avoids abrupt surprise failures. The exact policy must be tested against storage, redirect and abuse costs before it becomes a promise.
3. **Campaign organization:** labels for client, campaign, placement and purpose; simple CSV export.
4. **Fast destination correction:** edit a destination without regenerating the QR image.
5. **Useful, restrained analytics:** total scans and time trend first; only add location/device breakdown after privacy and data-quality review.
6. **Static-first honesty:** tell users when a static code is sufficient and make the static output downloadable without an account if technically practical.

### MVP scope recommendation

**P0 — first release**
- Static URL QR generation in browser; SVG and PNG export.
- Dynamic URL QR generation with unique opaque short code.
- Dynamic redirect endpoint with destination lookup.
- Authenticated dashboard to list, label, edit, pause and delete dynamic codes.
- Basic scan event count and daily trend.
- Downloadable QR asset and CSV export of the user's code metadata.
- Clear lifecycle/status UI: active, paused by owner, quota-limited, archived.
- Destination validation and abuse-report workflow.
- Per-account and per-IP rate limits.
- Audit record for destination changes.

**P1 — only after observed demand**
- Bulk CSV creation/import.
- Campaign folders or client workspaces.
- UTM builder.
- Scheduled destination changes.
- Custom domains.
- Advanced geo/device analytics.
- Team seats and agency white-labeling.

**Explicit non-goals for MVP**
- Digital business cards.
- Forms, event tickets, payment QR products or menu website builder.
- GPS tracking.
- Retargeting pixels and ad integrations.
- AI-generated QR art.
- Full marketing automation suite.
- Unlimited scans without a cost model.

## 5. Core lifecycle decision required

The largest product promise depends on what happens when a dynamic-code customer stops paying or exceeds a quota.

Three policy options:

| Option | Behavior | Advantage | Risk |
|---|---|---|---|
| A — Hard stop | Dynamic redirect stops immediately at expiry/quota | Simple cost boundary | Breaks printed material; damages trust |
| B — Grace + read-only | Existing destination continues during a defined grace period; editing/analytics may be limited | Reduces surprise; manageable transition | Still creates a future failure date |
| C — Redirect continuity | Existing redirects continue to the last saved destination; editing/analytics are disabled or capped | Strong trust promise | Ongoing abuse/infra cost; requires funded retention and abuse controls |

**Research recommendation:** Investigate Option C as the strongest differentiation, but do not promise it until cost and abuse modelling is complete. A safe initial compromise may be Option B with explicit notices and an export path. Pi MUST NOT implement a downgrade policy by guessing.

Required founder decision before billing implementation:
- What should happen to an existing dynamic code after cancellation?
- Is there a free redirect allowance after downgrade?
- What happens when a free or paid scan quota is exceeded?
- What is the account-closure and deletion policy?

## 6. Analytics definitions

Avoid ambiguous "unique scans" claims in MVP.

MVP metrics:
- `scan_events`: count of redirect requests received by the service, including repeat scans and likely automated previews.
- `human_estimated_scans`: do not expose until a documented bot-filtering method is tested.
- `daily_scans`: count of scan events grouped by UTC date.
- `last_scanned_at`: timestamp of most recent accepted event.
- `redirect_success_rate`: successful redirect responses divided by valid redirect requests, measured internally.

A QR redirect request is not proof that a human saw or engaged with the destination. Messaging apps, security scanners, link previews and crawlers may request URLs automatically. Do not label raw requests as unique people.

Privacy baseline:
- Do not collect precise GPS coordinates.
- Do not fingerprint devices.
- Do not store full IP addresses indefinitely.
- If coarse country/device reporting is later added, document source, approximation, retention and consent/legal review.
- Analytics should be aggregate by default.

## 7. Security and abuse model

Dynamic QR redirect infrastructure is a potential phishing amplifier. This is a core product risk, not a future polish item.

### Required controls

1. Accept only `https:` destinations in the initial dynamic URL product. If HTTP is later allowed, require a deliberate product/security decision.
2. Parse URLs with the platform URL parser; do not validate with `startsWith`, substring or ad-hoc regular expressions.
3. Reject embedded credentials, malformed hosts, control characters and unsupported schemes.
4. Do not fetch or preview user destinations from the Worker. This avoids turning destination validation into an SSRF feature.
5. Never expose a generic endpoint that accepts an arbitrary destination at redirect time. The redirect path must resolve an opaque code to a destination stored server-side.
6. Generate codes with a cryptographically secure random source; do not use sequential IDs.
7. Apply per-account creation limits, per-IP abuse limits and global circuit breakers.
8. Provide a public abuse-report path and an internal suspend/restore workflow.
9. Maintain an audit history for destination edits and administrative suspensions.
10. Use a visible interstitial or warning policy for destinations reported or classified as high risk; define appeal and false-positive handling.
11. Keep account authorization separate from public redirect resolution. A public scan must not expose dashboard metadata.
12. Log redirect outcomes safely without retaining unnecessary personal data.

OWASP's current redirect guidance warns that unvalidated redirects can be used for phishing and recommends strict parsing/allowlisting or server-side mapping. QRStudio's opaque-code-to-stored-destination model follows the server-side mapping approach; it must not accept an arbitrary `?url=` destination on the public redirect endpoint.

## 8. Suggested technical shape

This is a recommendation for the first implementation, subject to the Cloudflare platform baseline and product architecture.

- Frontend: React + Vite static assets.
- API and redirect: one product-specific Cloudflare Worker.
- Relational metadata: D1.
- Static QR generation: browser-side QR library; no server request needed.
- Dynamic QR image generation: can also be browser-side once the opaque redirect URL is returned.
- Analytics writes: bounded D1 insert or Queue only if measured traffic/latency justifies asynchronous processing.
- No R2 in P0 unless saved image assets or user-uploaded logos become a validated need.
- No Durable Object in P0 unless a concrete coordination requirement appears.
- No external QR rendering API.

### Redirect path invariants

- Redirect lookup MUST be indexed by the opaque public code.
- Missing, paused, deleted or suspended code behavior MUST be explicit and tested.
- A valid active code MUST resolve only to its currently stored destination.
- Analytics failure MUST NOT prevent a valid redirect.
- Redirect path MUST NOT require a logged-in session.
- Redirect response MUST use a temporary redirect (302 or 307) by default so destination edits take effect; permanent caching behavior needs a separate decision.
- Avoid long cache lifetimes for redirect responses; document cache headers and test that edits are visible promptly.
- Use a stable custom domain only after domain ownership and routing are configured and tested.

## 9. Pricing hypotheses — not recommendations yet

Competitor evidence shows paid entry points around $6.99–$9/month equivalent on annual billing for the cited vendors. This establishes a visible category price anchor, not what QRStudio can charge.

Do not set final prices until:
- The target segment is selected through interviews.
- The number of active dynamic codes and scans per customer is estimated.
- Redirect/analytics/storage costs are modelled.
- The downgrade policy is chosen.
- A small willingness-to-pay test is run.

Potential pricing dimensions:
- Active dynamic codes.
- Monthly redirect events.
- Analytics history.
- Number of client/campaign workspaces.
- Bulk creation/export.
- Custom domain.

Avoid pricing static QR downloads; they are commoditized and cheap to serve.

## 10. Validation plan

Run these before building P1 features.

### Experiment A — problem interviews

Interview 8–12 people from print shops, freelance marketers and small agencies. Do not pitch first. Ask them to show their current QR workflow and explain the last time a QR destination needed changing or a code stopped working.

Record:
- Number of active QR codes they manage.
- Number of clients/campaigns.
- How codes are named and organized.
- Whether destinations change after printing.
- Whether they have experienced plan expiry, scan caps or vendor lock-in.
- What they pay now and for what.
- Who is responsible when a QR code fails.
- Whether analytics are actually used in client reporting.

**Pass signal:** at least 4 interviewees independently describe a recurring management/continuity problem and can show an existing workaround or current spend. This is a directional discovery threshold, not statistical validation.

### Experiment B — landing page

Test two honest messages:
- A: "Manage every QR code across every client campaign."
- B: "Change printed QR destinations without reprinting—and know what happens if your plan changes."

Measure qualified demo requests or waitlist submissions from the selected segment, not generic traffic. Do not claim the product exists before it does.

### Experiment C — concierge workflow

Manually help 3–5 operators create and organize a small set of dynamic codes. Observe whether they return to edit destinations, check scans or export campaign records. This tests repeat value before advanced dashboard work.

### Stop/continue criteria

Continue only if:
- The segment has a recurring job, not just one-time QR generation.
- Users care about managing multiple codes or continuity.
- At least some users agree to pay for the tested workflow or commit to a paid pilot when available.
- Redirect and abuse costs can be bounded.

Stop or reposition if users mainly want free one-off static QR images, do not change destinations, and see no value in management or analytics.

## 11. Open questions and research gaps

| ID | Question | Priority | Blocks |
|---|---|---:|---|
| QR-R01 | Does the agency/print-operator segment have a frequent enough management problem? | P0 | Positioning |
| QR-R02 | What dynamic-code continuity policy is affordable and understandable? | P0 | Billing and lifecycle |
| QR-R03 | What are QR TIGER's current plans, limits and downgrade behavior? | P1 | Competitor completeness |
| QR-R04 | What do Bitly and Flowcode offer for QR-specific workflows and pricing? | P1 | Positioning |
| QR-R05 | Which QR library has the best maintained TypeScript/browser support and export quality? | P0 | Implementation dependency |
| QR-R06 | What privacy disclosures are required for scan analytics in target geographies? | P0 before analytics launch | Privacy/legal |
| QR-R07 | What is the real cost per million redirect events and analytics writes on the selected Cloudflare plan? | P0 before paid quotas | Pricing |
| QR-R08 | Which abuse-reporting and blocklist provider/process is viable for a small operator? | P1 | Abuse operations |

## 12. Decision summary for Pi

The following are implementation constraints, not suggestions:

- MUST support static QR generation without requiring a server-side QR image service.
- MUST separate static codes from dynamic redirect codes in the data model and UI.
- MUST use opaque random codes for dynamic redirects; MUST NOT use sequential public identifiers.
- MUST resolve dynamic destinations from server-side stored state; MUST NOT accept a raw destination URL on the public redirect endpoint.
- MUST ensure analytics failure does not block a valid redirect.
- MUST make code state and quota behavior visible to the owner.
- MUST NOT disable existing codes on downgrade until the founder explicitly approves a lifecycle policy.
- MUST NOT implement advanced geo/device tracking in P0.
- MUST include an abuse-report and suspension mechanism before public launch.
- MUST NOT claim unique human scans from raw redirect request counts.
- SHOULD keep static QR generation and download client-side.
- SHOULD avoid R2, Queues and Durable Objects in P0 unless measured requirements justify them.
- MUST mark the target segment, pricing and continuity policy as unvalidated until the experiments above are completed.

## 13. Sources

All sources checked 2026-12-15.

1. Uniqode, [Pricing](https://www.uniqode.com/pricing).
2. Uniqode Help Center, [Plans and pricing for QR Codes](https://docs.uniqode.com/en/articles/17025518-plans-and-pricing-for-qr-codes), published 2026-09-22.
3. Uniqode, [QR Code tracking and analytics](https://www.uniqode.com/qr-code-tracking).
4. QRCodeChimp, [Official pricing](https://www.qrcodechimp.com/pricing).
5. QRCodeChimp Help Center, [Validity of QR codes on free and paid plans](https://help.qrcodechimp.com/article/20-what-is-the-validity-of-my-qr-code-for-free-or-paid-plan).
6. QRCodeChimp Help Center, [Paid subscription features](https://help.qrcodechimp.com/article/309-what-features-do-i-get-with-a-paid-subscription).
7. OWASP Cheat Sheet Series, [Unvalidated Redirects and Forwards](https://cheatsheetseries.owasp.org/cheatsheets/Unvalidated_Redirects_and_Forwards_Cheat_Sheet.html).
8. OWASP, [Open Redirect](https://community.owasp.org/attacks/open_redirect).

**Research caveat:** Official vendor pages are evidence of the vendors' stated features and policies. They do not independently establish customer satisfaction, market share, churn, profitability or demand for QRStudio.
