# Foundry — Portfolio Decision and Validation Plan

**Decision date:** 2026-12-15  
**Status:** Working recommendation based on desk research only. No customer interviews, paid pilots or production metrics have been collected.  
**Purpose:** Decide what to validate first, what to prototype, and what to defer so the portfolio does not become five unfinished products.

## 1. Executive decision

Do not build all five products in parallel.

Recommended order:
1. **QRStudio — validate first.** Test the multi-client QR management and continuity problem with print providers, freelance marketers and small agencies. Build a minimal redirect proof only after interviews confirm repeated pain.
2. **Shotify — low-cost prototype candidate.** Its browser-local architecture makes a small prototype relatively cheap to test, but generic screenshot beautification is commoditized. Validate repeated product-update use before building subscriptions or team features.
3. **ChartShot — technical feasibility spike.** Prove a safe SVG renderer in Cloudflare Workers and interview developers who embed charts in emails/PDFs. Existing API competitors are strong; do not build a full dashboard until integration demand appears.
4. **MiniPage — pause pending segment selection.** Generic link-in-bio is crowded and free. Choose one professional niche and test a concierge page before implementation.
5. **PicForge — defer public launch.** Provider cost, moderation, refunds, retries and credit accounting create a larger operational surface. Run a controlled provider quality/cost experiment only after a recurring workflow is identified.

This is a sequencing recommendation, not a declaration that QRStudio is guaranteed to win.

## 2. Portfolio comparison

Scores below are qualitative decision aids (1 low, 5 high), not market measurements.

| Product | Differentiation hypothesis | Solo build feasibility | Operating-cost predictability | Market crowding risk | Current recommendation |
|---|---:|---:|---:|---:|---|
| QRStudio | 3 | 4 | 4 | 3 | Validate first |
| Shotify | 2 | 5 | 5 | 5 | Prototype cheaply |
| ChartShot | 2 | 3 | 4 | 5 | Technical spike + interviews |
| MiniPage | 1 | 4 | 5 | 5 | Pause until niche chosen |
| PicForge | 2 | 2 | 1 | 4 | Defer |

The table does not score founder interest or actual distribution advantage because those have not been measured.

## 3. Why QRStudio is first to validate

Evidence from Uniqode and QRCodeChimp shows that static QR codes are widely free and dynamic QR codes are tied to subscription/plan rules. This makes basic generation a weak paid proposition, but creates a concrete customer question: what happens to printed campaigns when an account changes plan or reaches a quota?

The hypothesis is narrow and testable:
- Interview operators who manage QR codes for multiple clients.
- Ask them to show their current spreadsheet/dashboard.
- Ask about destination edits after printing.
- Ask whether a QR outage or deactivation has caused client impact.
- Ask what they currently pay and what they would switch from.
- Do not pitch "lifetime redirects" until the economics are proven.

**Continue condition:** several independent interviewees describe recurring multi-code management or continuity pain and demonstrate an existing workaround, current spend or willingness to pilot.

**Stop condition:** users mainly generate one-off static codes and have no recurring management problem.

## 4. 14-day discovery sprint

This is a proposed schedule, not a claim that research has already happened.

### Days 1–3: recruit and interview
- Recruit 8–12 print providers, freelance marketers or small agencies.
- Conduct problem interviews without pitching the product.
- Capture current tools, code counts, client counts, edit frequency, analytics use and payment behavior.
- Record anonymized notes and explicit consent before storing identifiable interview data.

### Days 4–5: competitor and workflow verification
- Recheck QR TIGER, Bitly and Flowcode current features, pricing, downgrade and scan-cap behavior.
- Verify actual user workflows in trials/demos where permitted.
- Separate vendor claims from directly observed behavior.
- Model cost for 1k, 10k and 100k redirect events using current Cloudflare account pricing and measured D1 behavior.

### Days 6–8: concierge prototype
- Create a basic static QR generator and dynamic redirect proof.
- Do not add billing, custom domains, advanced analytics or team accounts.
- Give a small number of interviewees a controlled trial.
- Observe destination edits, code naming and reporting needs.

### Days 9–11: test Shotify in parallel, cheaply
- Ask 5–8 builders to show recent release visuals.
- Create a clickable/local prototype with four compositions.
- Observe whether users reuse it for multiple updates.
- Do not build cloud sync or AI.

### Days 12–14: decision review
- Compare evidence against pass/stop criteria.
- Write a decision memo.
- Choose one product to build, revise or stop.
- Record assumptions that remain unverified.

## 5. Validation scorecard

For each interview, record:
- Segment and role (avoid unnecessary personal data).
- Current workaround and tool.
- Frequency of the problem.
- Last concrete occurrence.
- Consequence of failure or delay.
- Current spend or time cost.
- Existing switching barriers.
- Evidence of repeat behavior.
- Willingness to test or pay.
- Verbatim quote only with permission.

Do not count compliments, hypothetical interest or waitlist signups as paid demand. Stronger signals are repeated use, integration into an existing workflow, a paid pilot where legally/account-eligible, or an explicit budget and decision process.

## 6. Portfolio operating rules

- One active implementation product at a time.
- Other products may have research spikes or throwaway prototypes, but no parallel production launch.
- Each product needs a measurable activation event and repeat-use metric before paid acquisition.
- Do not create shared infrastructure until at least two products have a stable real requirement for it.
- Keep products independently deployable and isolate customer data.
- Every product must have a documented kill switch for variable-cost or abuse-amplifiable features.
- No lifetime deal until recurring support and infrastructure obligations are understood.
- Do not promise unlimited usage.
- Do not use fabricated testimonials, customer logos, MRR or market-size claims.

## 7. Research gaps before a build commitment

| Product | Required evidence before commitment |
|---|---|
| QRStudio | Segment pain, continuity policy affordability, competitor downgrade behavior, cost per redirect |
| Shotify | Repeat release-visual frequency, export needs, repeat usage and paid feature |
| ChartShot | Recurring API use case, renderer compatibility, measured cost and integration commitment |
| MiniPage | One niche with unmet workflow, acquisition channel, switching reason |
| PicForge | Repeat image workflow, model quality/cost fit, terms, margin after retries/moderation/storage |

## 8. Decision record

**Current recommendation:** Start QRStudio discovery, run a small Shotify local prototype in parallel only if it does not delay QRStudio interviews, and keep the other three in research/feasibility status.

**Confidence:** Medium-low. This is based on desk research and build-cost reasoning, not customer validation.

**Revisit trigger:** After the 14-day discovery sprint or earlier if interviews strongly disconfirm the QRStudio continuity hypothesis.

