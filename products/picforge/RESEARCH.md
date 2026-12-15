# PicForge — Market, Competitor and Product Research

**Checked:** 2026-12-15  
**Status:** Dated provider/market desk research; no customer interviews or paid-demand validation.  
**Category:** AI image generation workflow with provider adapters, presets and job management.

## 1. Executive finding

PicForge is the most operationally risky of the five concepts. Calling an image-generation API is straightforward; building a reliable, profitable product around it is not. The business is exposed to variable inference costs, failed jobs, retries, abuse, moderation, provider outages, model changes, output storage and refund disputes.

A generic "AI image generator" is not a defensible position. The market already has model providers, direct model playgrounds and numerous wrappers. PicForge needs to solve a specific repeatable workflow for a narrow customer group.

Recommended hypothesis: **PicForge is a simple, predictable image-generation workspace for small online sellers and independent creators who repeatedly need consistent, commercially usable visual assets.** This is not validated. It should start with a small curated set of permitted use cases and models, not a marketplace of every model.

## 2. Customer and job hypothesis

Candidate segment: small online sellers and independent creators who repeatedly produce non-sensitive product/marketing visuals.

Job-to-be-done:
"When I need a new visual for a product listing or campaign, I need a repeatable preset and predictable output cost, so I can create consistent assets without learning several model-provider interfaces."

Trigger:
- New product or campaign.
- Need alternate backgrounds/compositions.
- Need multiple variations.
- Need a consistent visual style across a small catalog.
- Existing workflow across multiple provider dashboards is cumbersome.

Current alternatives:
- Direct provider interfaces and APIs.
- Replicate, fal and other inference providers.
- General-purpose creative software.
- Hiring a designer.
- Local open-source models (with hardware and maintenance cost).
- Doing nothing or reusing existing photography.

## 3. Provider evidence and cost snapshot

### fal

Sources:
- [FLUX API pricing guide](https://fal.ai/learn/tools/flux-image-generation-api)
- [Queue API documentation](https://fal.ai/docs/documentation/model-apis/inference/queue)

Checked 2026-12-15. fal's published guide lists example FLUX 3 rates:
- FLUX 3 Image: $0.048 per 1 MP image.
- FLUX 3 Klein: approximately $0.009 per 1 MP image.
- FLUX 3 Klein LoRA: $0.012 per megapixel.
- FLUX.1 schnell: $0.003 per megapixel.
- Prices vary by model, resolution and endpoint. The guide recommends querying the platform pricing API before a batch because the live endpoint price can change.

fal queue documentation:
- Async requests move through IN_QUEUE, IN_PROGRESS and COMPLETED.
- Requests can be polled or delivered through webhooks.
- The docs describe retry behavior for certain runner/network failures, including re-queueing up to 10 times.
- Store the request ID and use the returned operation URLs; do not invent queue URLs.
- Webhook signature verification is covered in provider documentation and MUST be implemented before trusting callbacks.

### Replicate

Sources:
- [Official pricing](https://replicate.com/pricing)
- [Webhook documentation](https://replicate.com/docs/topics/webhooks/setup-webhook/)

Checked 2026-12-15. Public pricing lists example model rates:
- FLUX 1.1 Pro: $0.04 per output image.
- FLUX Dev: $0.025 per output image.
- FLUX Schnell: $3 per 1,000 output images.
- Other models use different billing units, including runtime/hardware seconds. Always inspect the exact model version page and pricing at request time.

Replicate webhooks can emit start, output, logs and completed events depending on configuration. A prediction may generate multiple output events before a terminal completion event. The application must not treat every webhook delivery as a new billable completed job.

### Cost comparison — example base inference only

| Model/provider example | Published unit cost | 100 outputs | 1,000 outputs |
|---|---:|---:|---:|
| fal FLUX 3 Klein 1 MP | $0.009 | $0.90 | $9.00 |
| fal FLUX 3 Image 1 MP | $0.048 | $4.80 | $48.00 |
| Replicate FLUX Schnell | $0.003 | $0.30 | $3.00 |
| Replicate FLUX Dev | $0.025 | $2.50 | $25.00 |
| Replicate FLUX 1.1 Pro | $0.04 | $4.00 | $40.00 |

These figures are provider inference charges only. They exclude failed/duplicate requests where billable, retries, moderation, storage, delivery, payment fees, taxes, support, refunds and fraud. They are not retail prices or gross-margin forecasts.

## 4. Positioning hypothesis

"Consistent product visuals, without juggling model dashboards or guessing what each generation costs."

Differentiation to test:
1. Preset workflows tuned for a narrow task, not a giant prompt box.
2. Clear per-generation cost before confirmation.
3. Repeatable settings and saved project history.
4. Multiple provider adapters behind one stable product API.
5. Transparent failure/refund/credit behavior.
6. Export and deletion controls.
7. A curated model set with documented strengths, limitations and commercial terms.

Do not claim "commercially safe" or guarantee rights to generated outputs. Show the actual provider/model terms and tell users that rights and restrictions depend on the provider and their jurisdiction.

## 5. MVP recommendation

### P0
- One narrow target workflow, selected after interviews.
- One provider integration first; second provider only after adapter abstraction is proven.
- Small allowlisted model catalog.
- Prompt and preset form with validated parameters.
- Estimated cost displayed before submission.
- Explicit user confirmation before a billable job.
- Async job submission and status.
- Job history with input parameters, provider/model/version, timestamps and final state.
- Output preview and download.
- Credit/usage ledger with idempotent debit/refund rules.
- Provider webhook verification and duplicate-event handling.
- Moderation and abuse controls before public generation.
- Per-user daily/monthly spend caps and global kill switch.
- Clear failed/canceled/refunded state.

### P1
- Additional providers/models.
- Image-to-image editing and reference images.
- Batch jobs.
- Team workspaces.
- Preset sharing.
- Saved project collections.
- API access.
- Advanced editing and upscaling.

### Non-goals
- Training foundation models.
- Open-ended public model marketplace.
- Unlimited generation subscription.
- User-supplied custom LoRA/model hosting.
- Public prompt gallery in P0.
- Unreviewed image uploads or arbitrary reference-image sharing.
- Any workflow that facilitates disallowed or harmful content.

## 6. Critical job and credit state machine

The application must persist its own job state; provider status alone is not the product ledger.

Suggested states:
- `draft`: user is configuring; no provider call and no credit debit.
- `quoted`: estimated cost and policy checks passed; quote expires after a short documented period.
- `submitted`: provider accepted request; provider request ID stored; funds reserved.
- `queued`: provider reports waiting.
- `processing`: provider reports active generation.
- `succeeded`: output validated and stored; reserved credits become consumed.
- `failed`: terminal failure; reservation released or refunded according to documented provider billing evidence.
- `canceled`: cancellation confirmed; reservation released only after provider outcome/billing is reconciled.
- `review_required`: moderation requires manual review; output is not exposed until decision.
- `rejected`: policy violation; no output delivered; credit behavior follows a disclosed policy.

Transitions MUST be idempotent. Duplicate webhook deliveries cannot debit credits twice or create multiple output records.

### Credit ledger invariants

- Every reservation, consumption, release and refund is an immutable ledger entry.
- A balance is derived from ledger entries or maintained transactionally with reconciliation.
- One job can have at most one successful consumption entry.
- Provider request IDs are unique within a provider account.
- Webhook event IDs or stable event fingerprints are deduplicated.
- Never debit a user's balance based solely on a browser callback.
- Never mark a job succeeded until output retrieval, validation and storage succeed.
- Never refund automatically based only on a timeout; reconcile provider status/billing first.
- All ledger mutations are server-side and transactional.

## 7. Architecture recommendation

- Frontend: React/Vite.
- Control plane: Cloudflare Worker.
- Relational records: D1 (users, jobs, provider requests, model catalog, quotes, credit ledger, moderation cases).
- Async job orchestration: Cloudflare Queue for internal tasks where needed; provider's own durable queue for inference.
- Webhook endpoints: provider-specific signature verification, idempotency and strict payload validation.
- Output storage: private R2 bucket; issue short-lived authorized downloads or controlled public delivery after moderation.
- Provider adapter interface: normalized submit/status/cancel/result/pricing methods.
- One provider integration in P0.

Provider credentials MUST remain server-side. Do not call inference providers directly from the browser. The frontend receives only PicForge job IDs and safe status data.

### Adapter contract concept

Each adapter should expose:
- `getPrice(model, parameters)` — returns price, currency, billing unit, checked timestamp and provider version.
- `submit(jobInput, idempotencyKey)` — returns provider request ID and status/result URLs.
- `getStatus(providerRequestId)` — normalized provider state.
- `cancel(providerRequestId)` — best-effort cancellation result.
- `getResult(providerRequestId)` — output metadata and source URL.
- `verifyWebhook(request)` — signature verification over raw bytes.

Do not assume providers have identical cancellation, retry, retention or billing semantics. Preserve provider-specific evidence in the job record.

## 8. Cost, pricing and unit economics

Every model/parameter combination needs a live or recently checked cost quote. Model prices can change, and image size/resolution can change the bill.

Before exposing a generation option:
1. Fetch or verify current provider pricing.
2. Estimate provider cost for the exact model, resolution and output count.
3. Add a configurable safety margin for variable/secondary costs.
4. Apply per-user and global spend caps.
5. Show the customer the PicForge price before submission.
6. Reconcile actual provider billing after completion.
7. Compare actual versus estimated cost and disable a model if margin falls below the approved floor.

A pricing formula should be explicit:
`customer_price = provider_cost + moderation_cost + storage_delivery_cost + payment_cost + risk_buffer + target_contribution_margin`

This formula is conceptual; actual price setting must account for fixed costs, taxes, refunds and competitive willingness to pay. Do not invent a markup percentage.

Required financial dashboard metrics:
- Provider cost per successful output.
- Provider cost per failed output.
- Average outputs per job.
- Cost of retries.
- Storage GB-month and download bandwidth.
- Revenue per paid job.
- Refund/chargeback rate.
- Contribution margin by model and preset.
- Spend per account/day/month.
- Provider price drift.

A model must be automatically disabled or moved to manual approval if its verified price exceeds the configured safety threshold.

## 9. Moderation, safety and abuse

Image generation is a public abuse surface. Before public launch, define and test:
- Prompt moderation before provider submission.
- Reference-image validation and moderation if uploads are supported.
- Provider safety settings and policy requirements.
- Output review policy where required.
- Rate limits and spend caps.
- Account suspension and appeal process.
- Abuse-report handling.
- Logging and retention limits.
- Provider-specific prohibited-use requirements.

Do not build features intended to evade provider safety systems, disable required moderation, or route requests to a provider to bypass another provider's restrictions. The product must apply its own policy checks and honor provider terms.

Private-by-default output storage is recommended. Do not publish user generations into a public gallery by default. Use signed/authorized downloads, short retention for temporary files and explicit user deletion. Avoid storing prompts longer than needed for history and support; make retention visible.

## 10. Validation plan

Interview 8–10 target users in the selected narrow workflow. Ask to see recent visual production, current providers/tools, monthly output volume and exact repetitive steps.

Test:
- Whether presets save meaningful time.
- Whether users need multiple models or one reliable model.
- Whether cost predictability is a real pain.
- Whether repeat generations happen weekly/monthly.
- Whether output is used commercially and what terms they need.
- What quality failures cause rework.
- Whether users would pay per output or prefer a subscription.

Build a concierge pilot with a manually approved small model catalog and strict spend caps. Measure successful output rate, rework, repeat usage, cost variance and support time.

Do not launch a high-quota free tier. A small number of controlled trial outputs is safer until cost and abuse patterns are measured.

## 11. Open research

| ID | Question | Priority |
|---|---|---:|
| PF-R01 | Which narrow customer workflow has recurring paid demand? | P0 |
| PF-R02 | Which provider/model has best quality-cost fit for that workflow? | P0 |
| PF-R03 | What are exact current provider terms, data retention and commercial-use terms? | P0 |
| PF-R04 | Which moderation approach is required by provider and product policy? | P0 |
| PF-R05 | What is cost variance by resolution, retries and failure type? | P0 |
| PF-R06 | Can cancellation reliably prevent further billable work? | P1 |
| PF-R07 | What retention/storage policy balances user history and cost? | P0 |
| PF-R08 | What payment/credit rules and refund disclosures are permitted for the intended operator/account? | P0 before billing |

## 12. Implementation decisions for Pi

- MUST start with one target workflow and one provider.
- MUST keep provider credentials server-side.
- MUST use asynchronous jobs and persist PicForge's own state machine.
- MUST verify webhooks and deduplicate all provider events.
- MUST implement immutable credit ledger entries and idempotent accounting.
- MUST show estimated cost and require confirmation before billable submission.
- MUST enforce per-user and global spend caps with a kill switch.
- MUST reconcile provider cost before final consumption/refund.
- MUST moderate prompts and reference inputs before provider submission where required.
- MUST keep outputs private by default and provide deletion.
- MUST NOT promise unlimited generation.
- MUST NOT bypass provider moderation or terms.
- MUST NOT implement subscription/credit sales until pricing, refund rules and account eligibility are reviewed.
- MUST label customer demand and margin as unvalidated until measured.

## 13. Sources

1. fal, [FLUX image-generation API pricing guide](https://fal.ai/learn/tools/flux-image-generation-api), checked 2026-12-15.
2. fal, [Queue API documentation](https://fal.ai/docs/documentation/model-apis/inference/queue), checked 2026-12-15.
3. Replicate, [Pricing](https://replicate.com/pricing), checked 2026-12-15.
4. Replicate, [Webhook setup](https://replicate.com/docs/topics/webhooks/setup-webhook/), checked 2026-12-15.

