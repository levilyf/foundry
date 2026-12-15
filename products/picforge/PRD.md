# PicForge — Product Requirements Document

**Status:** Discovery and unit-economics specification; customer workflow and margin remain unvalidated.  
**Research:** [RESEARCH.md](RESEARCH.md)  
**Implementation contract:** [IMPLEMENTATION-HANDOFF.md](IMPLEMENTATION-HANDOFF.md)

## 1. Product definition

PicForge is a curated image-generation workspace for one narrow repeatable workflow. The initial hypothesis is consistent product/marketing visuals for small online sellers or independent creators, with predictable pricing and a repeatable preset workflow.

It is not a generic AI model marketplace.

## 2. Job to be done

"When I need a new visual for a product listing or campaign, I need a repeatable preset and predictable output cost, so I can create consistent assets without juggling several model-provider interfaces."

The target workflow and provider must be selected through interviews and a cost/quality test before production integration.

## 3. P0 functional requirements

| ID | Requirement |
|---|---|
| PF-F-001 | User can browse a small curated catalog of approved presets/models. |
| PF-F-002 | User can submit prompt and bounded parameters. |
| PF-F-003 | Server validates and moderates input before provider submission where required. |
| PF-F-004 | Server retrieves/verifies current model pricing for the exact parameters. |
| PF-F-005 | User sees estimated customer charge before confirming. |
| PF-F-006 | Server reserves credits transactionally before submission. |
| PF-F-007 | Job runs asynchronously with persisted PicForge state. |
| PF-F-008 | Provider webhooks are signature-verified and deduplicated. |
| PF-F-009 | User sees queued, processing, succeeded, failed, canceled or review-required state. |
| PF-F-010 | Output is stored privately and downloaded through authorization. |
| PF-F-011 | Credit ledger is append-only and idempotent. |
| PF-F-012 | Per-account spend caps and global kill switch exist. |
| PF-F-013 | User can delete generated assets under documented retention policy. |

## 4. P0 non-goals

No unlimited generation, public model marketplace, second provider, custom LoRA hosting, public gallery, batch generation, user-supplied model code or subscription/credit sales before economics and eligibility review.

## 5. Reliability, safety and cost requirements

- Provider credentials stay server-side.
- Every job has an idempotency key and provider request ID.
- Duplicate/out-of-order webhooks cannot double-debit or regress state.
- Provider timeout is not treated as proof of failure/cancellation.
- Cost quote is timestamped and expires.
- Failed/canceled job credit behavior is disclosed and reconciled against provider billing.
- Moderation requirements and provider terms are enforced; no bypass features.
- Output is private by default.
- Provider price drift can disable a model automatically.
- Spend caps and kill switch are tested before public launch.

## 6. Success metrics

Track successful output rate, cost per successful output, provider failure/retry rate, quote-to-actual cost variance, time to completion, repeat generation rate, rework, refund rate, moderation review rate and contribution margin per model/preset.

## 7. Launch gates

- One workflow and one provider selected.
- Current provider pricing, terms, data retention and output-use terms reviewed.
- Quote and cost reconciliation tested.
- Ledger passes concurrency/idempotency tests.
- Webhook verification and state machine pass failure tests.
- Moderation and abuse response operational.
- Spend cap and kill switch tested.
- Repeat use and willingness to pay demonstrated before expanding catalog.
