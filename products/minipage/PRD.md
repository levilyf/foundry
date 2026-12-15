# MiniPage — Product Requirements Document

**Status:** Discovery specification; target segment is not selected.  
**Research:** [RESEARCH.md](RESEARCH.md)  
**Implementation contract:** [IMPLEMENTATION-HANDOFF.md](IMPLEMENTATION-HANDOFF.md)

## 1. Product definition

MiniPage is a focused, mobile-first public mini-site for one validated professional segment. Its purpose is to explain what the owner offers and give visitors one obvious next step.

It is not a generic Linktree clone, full website builder, creator store or marketing automation suite.

## 2. Job to be done

"When someone asks what I offer or how to contact me, I need one mobile-friendly page that explains my service and gives them one obvious next step, so I don't have to send multiple links or build a full website."

The exact segment must be chosen through interviews before vertical-specific templates are built.

## 3. P0 functional requirements

| ID | Requirement |
|---|---|
| MP-F-001 | Account owner can create one page draft. |
| MP-F-002 | Owner can edit title, description, avatar, theme and SEO metadata. |
| MP-F-003 | Owner can configure one primary CTA and ordered secondary links. |
| MP-F-004 | Owner can preview draft privately before publishing. |
| MP-F-005 | Owner can publish and unpublish page. |
| MP-F-006 | Public route serves only published pages. |
| MP-F-007 | Owner can see aggregate daily page views and outbound clicks. |
| MP-F-008 | Owner can export structured page data as JSON. |
| MP-F-009 | Visitors can report abuse. |
| MP-F-010 | Operator can suspend/restore a page with an audit reason. |
| MP-F-011 | External destinations are HTTPS-only in P0. |
| MP-F-012 | Page renders responsively and accessibly. |

## 4. P0 non-goals

No custom domains, multiple pages, team accounts, checkout, digital products, email automation, social scheduling, third-party pixels, arbitrary embeds, custom scripts or user-defined CSS.

## 5. UX and security requirements

- Structured editor, not freeform canvas.
- Mobile preview is always available.
- Draft and published state are clearly distinct.
- One primary CTA is visually clear.
- No raw HTML or script fields.
- Public links resolve only to stored destinations.
- Owner APIs enforce object-level authorization.
- Analytics are aggregate events, not unique humans.
- Suspended pages never render owner content.
- Public abuse reporting and moderation exist before launch.
- Cache invalidation has a documented and tested stale window.

## 6. Success metrics

Measure page publish completion, time to publish, page shares, repeat edits, outbound click events, repeat active owners, abuse reports and support load. Validate whether one segment repeatedly shares and updates pages; signups alone are not enough.

## 7. Launch gates

- Initial segment and template selected from customer discovery.
- Draft/public separation and authorization tests pass.
- URL validation, XSS and open-redirect tests pass.
- Abuse report and suspension workflow operational.
- Cache behavior and analytics semantics documented.
- Small cohort uses pages in real customer acquisition/contact workflows.
