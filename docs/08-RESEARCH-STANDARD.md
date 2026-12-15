# Foundry Research Standard

**Document type:** Normative operating standard  
**Applies to:** Portfolio strategy, product discovery, competitor research, technical feasibility, platform selection, pricing and launch decisions.  
**Owner:** Foundry research assistant. Pi consumes the resulting decisions and evidence; Pi must not invent missing research.  
**Status:** Active standard, 2026-12-15.

## 1. Why this exists

A coding agent can generate plausible explanations faster than it can establish whether those explanations are true. Foundry must not confuse fluency with evidence.

This standard defines the research artifact that must exist before a major product or architecture decision is treated as settled. It is designed for AI-to-AI handoff: the researcher produces evidence and a decision; the implementation agent receives an unambiguous instruction, constraints, acceptance criteria and known unknowns.

## 2. Required research record

Every material research claim must have a record with these fields:

| Field | Required meaning |
|---|---|
| Claim ID | Stable ID, e.g. `QR-MKT-004` |
| Claim | One falsifiable statement, not a paragraph of mixed claims |
| Claim type | Market / user / competitor / pricing / platform / security / legal / operational |
| Evidence class | Verified / Measured / Assumption / Unverified |
| Evidence | Short paraphrase of what the source actually establishes |
| Source | Direct URL, publisher, page/document title |
| Source date | Publication/update date when available |
| Checked date | Date researcher inspected it |
| Scope | Geography, plan tier, product version, user segment, date range |
| Confidence | High / Medium / Low, with reason |
| Consequence | What decision changes if this claim is true or false |
| Recheck trigger | Date, launch gate, usage threshold or upstream change |

A source supports only what it actually says. A pricing page proves the displayed price for the stated plan/term, not willingness to pay. A competitor landing page proves a stated feature, not customer satisfaction. A founder revenue screenshot is not audited financial evidence.

## 3. Evidence hierarchy

Use sources in this order:

1. Primary technical documentation, API references, changelogs, pricing pages, terms and security advisories.
2. Official product pages, help centers and status pages.
3. Directly observable product behavior in a current trial/demo, recorded with date and plan.
4. Reputable independent reporting and specialist publications.
5. Public user discussions, reviews and forums as qualitative evidence.
6. Search snippets, aggregators and unsourced estimates only as leads, never final support for high-impact claims.

For competitor research, separate:
- **Observed:** what the current product demonstrably does.
- **Claimed:** what the vendor says it does.
- **Reported:** what users/reviewers say.
- **Inferred:** what Foundry believes this implies.

Do not collapse these into a single "competitor feature" fact.

## 4. Market research method

For each product, research a narrow initial customer segment rather than treating "everyone" as the audience.

Required outputs:
1. Job-to-be-done statement: "When [situation], [specific user] needs to [job], so they can [outcome]."
2. Current alternatives: direct competitors, indirect tools, manual workarounds and doing nothing.
3. Trigger and frequency: what event causes the user to seek a solution, and how often it occurs.
4. Pain evidence: direct quotes only when short, attributed and lawful; otherwise paraphrase with source.
5. Switching friction: data migration, habits, team workflows, integrations and trust.
6. Buying context: who chooses, who pays, budget owner, procurement friction and payment constraints.
7. Distribution path: where the segment already gathers and how a new product can reach it.
8. Disconfirming evidence: strongest reasons the idea may not work.
9. Validation experiment: a cheap test with audience, action, metric, threshold and stop date.

Do not write "high demand" without observable evidence. Five interviews are a discovery starting point, not statistical proof. Landing-page signups are interest signals, not paid demand. A paid pilot or repeated use is stronger evidence.

## 5. Competitor comparison protocol

For each relevant competitor, capture:
- Product and official URL.
- Target audience/use case.
- Current public plans and exact billing cadence/currency.
- Core workflow and important limits.
- Export/data portability and lock-in.
- Integrations and platform dependencies.
- Privacy/security statements relevant to the product.
- Free-tier restrictions.
- Observed product gaps and evidence source.
- Confidence and last-checked date.

Compare like with like. Do not compare monthly prices with annual-billing equivalents without labeling the difference. Do not infer a feature is absent merely because it is not visible on a marketing page.

The objective is not to clone a competitor's feature list. Find a repeated user job that is underserved and a wedge Foundry can distribute and support.

## 6. Pricing and unit economics

Every pricing proposal is a hypothesis until users pay.

For each proposed tier specify:
- Customer segment and job unlocked.
- Price, currency and billing cadence.
- Included quota and overage behavior.
- Variable cost drivers.
- Support/refund/fraud exposure.
- Gross-margin model at low, expected and stress usage.
- Upgrade trigger and cancellation behavior.
- Free-tier abuse exposure.

For usage-based products, calculate cost per successful customer outcome, not just cost per API call. Include failed jobs, retries, storage, bandwidth, rendering, moderation, email, payment fees, support and refunds where relevant.

Show formulas and assumptions. If a provider price is volatile, add a price recheck date and a kill switch or margin floor. Never present hypothetical MRR, competitor revenue estimates or forecast tables as expected earnings.

## 7. Technical research protocol

For every external platform or dependency that materially affects architecture, record:
- Exact product/service and feature.
- Required plan or account entitlement.
- Runtime compatibility and supported APIs.
- Current hard limits and soft limits.
- Pricing dimensions and included allocations.
- Failure modes, consistency semantics and retry behavior.
- Data residency, retention and deletion behavior where relevant.
- Security model and permission requirements.
- Known platform lock-in.
- Fallback or migration path.
- Official documentation URL and checked date.

Check docs and changelogs, not only blog posts. Pin dependency versions in the implementation repo and verify actual installed APIs. Treat platform limits as dated facts that can change.

## 8. Security and abuse research

Threat-model the product's actual abuse surface. At minimum ask:
- Can the product be used to host or distribute harmful, deceptive or infringing content?
- Can a user cause the service to fetch arbitrary URLs or access internal networks?
- Can a public identifier be enumerated?
- Can an attacker exhaust CPU, storage, queue capacity, provider credits or email quota?
- Can an unauthenticated user mutate or view another user's objects?
- Can analytics reveal sensitive behavior?
- Can user-generated HTML/SVG/URLs execute or redirect unexpectedly?
- Can refunds, credits, retries or webhooks be replayed?

For each threat record asset, actor, entry point, impact, mitigations, detection, response and residual risk. "Use best practices" is not a mitigation.

## 9. Decision memo format

A decision memo must contain:

1. **Decision requested** — one sentence.
2. **Recommendation** — one choice, not an unranked list.
3. **Why** — evidence-linked reasoning.
4. **Alternatives considered** — at least two where the choice is material.
5. **Trade-offs** — cost, complexity, performance, security, lock-in and time.
6. **Assumptions** — explicit and testable.
7. **What would change the recommendation** — measurable disconfirming evidence.
8. **Implementation consequences** — exact interfaces, data, migrations, tasks or constraints.
9. **Confidence** — High / Medium / Low.
10. **Revisit trigger** — date or metric.

## 10. Handoff contract for Pi

Research is not complete until it can be implemented without guessing.

Every research handoff must include:

- **Normative decision:** use MUST / MUST NOT / SHOULD / MAY precisely.
- **Scope:** what is included and excluded.
- **Terms:** define domain-specific nouns once.
- **Inputs and outputs:** concrete types and JSON examples.
- **State transitions:** explicit lifecycle, including failure and retry.
- **Acceptance criteria:** Given / When / Then, observable and testable.
- **Limits:** maximum sizes, timeouts, quotas, pagination and concurrency where known.
- **Security invariants:** properties that must always hold.
- **Open questions:** only questions that genuinely block or change the implementation.
- **Evidence links:** direct sources, dates and what each source supports.

Use "MUST" for release-blocking requirements, "SHOULD" for strong defaults with documented exceptions, and "MAY" for optional behavior. Avoid vague adjectives without measurable definitions.

### Good handoff

> MUST reject a chart request when the serialized configuration exceeds 64 KiB. Return HTTP 413 with error code `REQUEST_TOO_LARGE`. The limit is checked before parsing/rendering. Add tests for 65,535 bytes, 65,536 bytes and 65,537 bytes.

### Bad handoff

> Make chart requests secure and handle large payloads properly.

## 11. Research freshness

Default recheck triggers:
- Pricing, quotas and platform limits: before implementation relying on them, before launch, and after provider changelog notices.
- Competitor prices/features: within 30 days of a pricing or positioning decision.
- Security advisories: before release and whenever dependency alerts appear.
- Legal/provider eligibility: before accepting payments or collecting regulated/sensitive data.
- Market assumptions: after each validation experiment and at the scheduled stop/continue review.

A dated research snapshot is not a permanent guarantee. The coding agent must not silently treat an old snapshot as current.

## 12. Research completion checklist

- [ ] Claims are atomic and classified.
- [ ] Primary sources support technical and pricing claims.
- [ ] Sources have direct URLs and checked dates.
- [ ] Competitor facts are separated from interpretation.
- [ ] Disconfirming evidence is included.
- [ ] Market claims are not inferred from search volume alone.
- [ ] Pricing includes variable costs and stress scenarios.
- [ ] Security and abuse surfaces are mapped.
- [ ] Recommendation has alternatives and confidence.
- [ ] Pi can implement the decision without inventing behavior.
- [ ] Unverified facts and recheck triggers are visible.
