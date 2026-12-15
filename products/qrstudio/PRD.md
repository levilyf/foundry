# QRStudio — Product Requirements Document

**Status:** Discovery/MVP specification. The customer segment and willingness to pay remain unvalidated.  
**Research:** [RESEARCH.md](RESEARCH.md) for dated competitor evidence, risks and validation plan.  
**Implementation contract:** [IMPLEMENTATION-HANDOFF.md](IMPLEMENTATION-HANDOFF.md).

## 1. Product definition

QRStudio helps an operator create and manage QR codes used in physical campaigns. The core promise is not "make a QR code"; it is "know what each printed code points to, correct a destination without reprinting, and understand the code's lifecycle."

### Initial customer hypothesis

Independent print providers, freelance marketers and small agencies that manage QR codes for several small-business clients.

This is a hypothesis to test, not a confirmed target market. Do not build team billing, agency white-labeling or complex client permissions until interviews demonstrate repeated demand.

### Job to be done

"When I create QR codes for multiple client campaigns, I need to know which printed code points where, whether it is still working, and what happens if a plan or quota changes, so I can avoid client-facing failures and maintain campaigns without reprinting."

## 2. Product principles

1. **Static means static:** the destination is encoded in the QR itself. Static codes do not depend on QRStudio's redirect service.
2. **Dynamic means managed:** the QR encodes a QRStudio redirect URL that resolves to a stored destination.
3. **No surprise deactivation:** the product must clearly explain dynamic-code lifecycle, quotas and downgrade behavior before a user prints a code.
4. **Honest analytics:** a redirect request is a scan event, not proof of a unique human visitor.
5. **Exportability:** users should be able to export their code metadata and destinations.
6. **Safety is core:** QRStudio must actively address phishing and abusive redirects.

## 3. MVP scope

### P0 — first public release

- Static URL QR generation in the browser.
- SVG and PNG download for static codes.
- Dynamic URL QR creation with an opaque public code.
- Public redirect endpoint backed by server-side destination state.
- Authenticated dashboard to list, label, edit, pause and delete dynamic codes.
- Basic scan-event count and daily trend.
- Last-scan timestamp.
- QR image download for dynamic codes.
- CSV export of code metadata and destinations.
- Visible state labels: active, paused by owner, quota-limited, archived.
- HTTPS destination validation.
- Destination-change audit history.
- Account/IP rate limits and global abuse controls.
- Public abuse-report path and operator suspension workflow.

### P1 — only after customer evidence

- Bulk CSV import and creation.
- Campaign folders/client workspaces.
- UTM builder.
- Scheduled destination changes.
- Custom domains.
- Advanced location/device analytics after privacy review.
- Team seats and agency white-labeling.

### Explicit non-goals for P0

Digital business cards, forms, ticketing, payment QR products, menu website builder, GPS tracking, retargeting pixels, marketing automation, AI QR art, advanced attribution and enterprise SSO.

## 4. Functional requirements

| ID | Requirement | Priority |
|---|---|---:|
| QR-F-001 | A visitor can generate a static QR for a valid URL without creating an account. | P0 |
| QR-F-002 | Static QR generation occurs client-side; no server image-rendering API is required. | P0 |
| QR-F-003 | A signed-in owner can create a dynamic URL code. | P0 |
| QR-F-004 | Dynamic codes use an opaque cryptographically random public identifier. | P0 |
| QR-F-005 | The public redirect route resolves the identifier to the current stored destination. | P0 |
| QR-F-006 | An authorized owner can update the destination without changing the QR image. | P0 |
| QR-F-007 | An authorized owner can pause, resume and delete a dynamic code. | P0 |
| QR-F-008 | A dashboard lists code label, destination host, state, created time and last scan time. | P0 |
| QR-F-009 | The owner can see total scan events and daily event counts. | P0 |
| QR-F-010 | The owner can export code metadata and current destinations as CSV. | P0 |
| QR-F-011 | Destination edits are recorded in an audit history. | P0 |
| QR-F-012 | A public user can submit an abuse report for a dynamic code. | P0 |
| QR-F-013 | An operator can suspend a reported code with a recorded reason. | P0 |
| QR-F-014 | The UI explains that scan events may include bots/link previews and are not unique people. | P0 |
| QR-F-015 | Quota and downgrade behavior is displayed before a user creates a code subject to that policy. | P0 |
| QR-F-016 | Bulk creation and campaign folders are available. | P1 |
| QR-F-017 | Custom domains are available. | P1 |

## 5. Lifecycle behavior — unresolved launch decision

The dynamic-code downgrade and quota policy is a P0 product decision but is not yet approved.

Candidate policies:
- Hard stop at expiry/quota.
- Grace period with read-only restrictions.
- Existing redirects continue to the last saved destination while editing/analytics are disabled or capped.

**MUST NOT implement any automatic deactivation policy until the founder approves the exact behavior.** Do not claim perpetual operation until the redirect cost and abuse model are funded and tested.

Before billing is implemented, decide:
- What happens after cancellation?
- What happens after a quota is reached?
- Is there a free redirect allowance after downgrade?
- What happens when the account is closed?
- How long is the grace period, if any?

## 6. Analytics definitions

- `scan_events`: number of valid redirect requests accepted by QRStudio, including repeat requests and automated previews.
- `daily_scans`: scan events grouped by UTC date.
- `last_scanned_at`: timestamp of the most recent accepted scan event.
- `redirect_success_rate`: internal successful redirect responses divided by valid redirect requests.

Do not expose "unique visitors" or "people reached" in P0. Do not fingerprint devices or collect precise GPS.

## 7. Security and privacy requirements

- Only HTTPS destinations in P0.
- Use a standards-compliant URL parser; never validate URLs with substring or prefix checks.
- Reject embedded credentials, malformed hosts, unsupported schemes and control characters.
- Do not fetch destination URLs server-side.
- Public redirect route accepts only an opaque code, never an arbitrary target URL.
- A valid redirect must not depend on a logged-in session.
- Analytics failure must not block redirect success.
- Apply account/IP creation and scan-abuse controls.
- Keep private dashboard metadata inaccessible through public redirect routes.
- Provide abuse reporting and operator suspension before public launch.
- Avoid full IP retention, precise GPS and device fingerprinting.
- Document analytics retention and deletion before release.

## 8. UX requirements

### Static generator
- URL input with inline validation.
- Immediate QR preview.
- SVG and PNG export.
- Clear label: "Static — destination is embedded and cannot be edited later."
- Explain that scan analytics are not available for static codes.

### Dynamic code creation
- Explain that the QR contains a QRStudio redirect URL.
- Show destination and lifecycle/quota terms before final creation.
- Preview and download the QR.
- Confirm the code is active and show its public URL.

### Dashboard
- Useful empty state with a create action.
- Search by label/destination host.
- State badge and last scan timestamp.
- Edit destination, pause/resume and delete actions with confirmation.
- Analytics panel with UTC date range and definition of scan events.
- CSV export with clear column names.

### Public redirect
- Fast, minimal redirect response.
- Paused/suspended/deleted code behavior must be explicit.
- Do not leak owner email, internal IDs, analytics or destination-edit history.

## 9. Success metrics

Do not set numerical targets until a baseline exists.

Track:
- Static QR generation completion.
- Dynamic QR activation rate.
- Time from signup to first working dynamic code.
- Percentage of owners who edit a destination after creation.
- Repeat dashboard use.
- Codes per active account.
- Redirect success rate and p50/p95 latency.
- Abuse reports per 1,000 active codes.
- Support burden per active account.
- Paid conversion and retention after payment eligibility/compliance is established.

## 10. Launch gates

Do not launch publicly until:
- Redirect lookup and edit behavior are tested.
- Cache headers ensure destination edits become effective within the documented window.
- Analytics failure cannot break redirects.
- Abuse reporting and suspension are operational.
- Downgrade, quota, cancellation and deletion policies are approved and visible.
- Privacy disclosures and data retention are reviewed for target markets.
- Cost per redirect and per active code is measured.
- A small real-user validation experiment has been completed.

## 11. Evidence and open questions

Use [RESEARCH.md](RESEARCH.md) as the current evidence record. The following remain unvalidated:
- Initial segment and repeat frequency.
- Willingness to pay.
- Dynamic-code continuity policy.
- Competitor coverage beyond Uniqode and QRCodeChimp.
- Privacy requirements for future analytics dimensions.
- Cost per million redirects and analytics writes.

Do not mark these questions resolved without new evidence and an updated research record.
