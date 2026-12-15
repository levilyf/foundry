# PicForge — Implementation Handoff

**Status:** Proposed contract; target workflow, model selection and economics remain unvalidated.  
**P0 rule:** One target workflow, one provider, small model allowlist, bounded spend. No marketplace.

## 1. P0 user journey

1. User chooses a curated preset and model.
2. User enters a prompt and permitted options.
3. Server validates input and runs policy/moderation checks.
4. Server retrieves or verifies the current provider quote.
5. UI displays the estimated customer charge and included output count.
6. User explicitly confirms generation.
7. Server reserves credits transactionally and creates a PicForge job.
8. Provider adapter submits the request using a stable idempotency key.
9. Provider status/webhook updates the persisted job state.
10. Output is retrieved, validated, moderated as required, stored privately in R2 and made available through authorized download.
11. Ledger reconciles reserved credits into consumed, released or refunded entries.

A browser callback MUST NOT directly change job status or credit balance.

## 2. P0 API

Base: `/api/v1`. Browser routes use authenticated session. Provider webhooks use independent signature authentication.

- `GET /catalog`: list enabled presets/models, constraints, quote availability and current price timestamp.
- `POST /quotes`: validate parameters and return an expiring quote.
- `POST /jobs`: create job using quote ID and idempotency key; reserve credits.
- `GET /jobs/:id`: return safe job status and progress.
- `POST /jobs/:id/cancel`: request provider cancellation; do not assume it succeeded.
- `GET /jobs/:id/download`: authorize and issue short-lived download response.
- `GET /usage`: account usage and ledger summary.
- `POST /webhooks/:provider`: provider-specific signature verification and event deduplication.
- `POST /abuse-reports`: report an output or account.

Quote example:
```json
{
  "preset_id": "product-clean-background",
  "model_id": "approved-model-alias",
  "prompt": "A ceramic coffee mug on a neutral studio background",
  "parameters": { "width": 1024, "height": 1024, "outputs": 1 }
}
```

Quote response:
```json
{
  "quote_id": "quote_opaque",
  "expires_at": "2026-12-15T12:05:00Z",
  "estimated_customer_credits": 8,
  "currency": "USD",
  "estimated_provider_cost": { "amount": "0.009", "currency": "USD" },
  "price_checked_at": "2026-12-15T12:00:00Z",
  "disclaimer": "Final provider cost may vary; the displayed customer charge is fixed for this quote."
}
```

The numeric example is illustrative only. Do not use it as a real live price; quote service must calculate from the enabled model's current provider pricing.

## 3. Data model

### generation_jobs
- `id` TEXT primary key.
- `account_id` TEXT not null, indexed.
- `quote_id` TEXT not null.
- `provider` TEXT not null.
- `provider_model` TEXT not null.
- `provider_version` TEXT nullable.
- `provider_request_id` TEXT nullable, unique with provider.
- `state` TEXT not null.
- `input_json_redacted` TEXT not null.
- `estimated_provider_cost` TEXT not null.
- `actual_provider_cost` TEXT nullable.
- `created_at`, `updated_at`, `completed_at` INTEGER.
- `failure_code` TEXT nullable.

### credit_ledger
- `id` TEXT primary key.
- `account_id` TEXT not null, indexed.
- `job_id` TEXT nullable, indexed.
- `entry_type` TEXT CHECK in grant/reserve/consume/release/refund/adjustment.
- `amount` INTEGER not null (signed convention documented).
- `idempotency_key` TEXT unique not null.
- `created_at` INTEGER not null.
- `reason_code` TEXT not null.

### provider_events
- `id` TEXT primary key.
- `provider` TEXT not null.
- `provider_event_id` TEXT not null.
- `job_id` TEXT nullable.
- `received_at` INTEGER not null.
- `signature_valid` INTEGER not null.
- `payload_hash` TEXT not null.
- Unique constraint on `provider, provider_event_id`.

### generated_assets
- `id` TEXT primary key.
- `job_id` TEXT not null, indexed.
- `object_key` TEXT unique not null.
- `mime_type` TEXT not null.
- `byte_size` INTEGER not null.
- `width`, `height` INTEGER not null.
- `moderation_state` TEXT not null.
- `created_at`, `expires_at` INTEGER nullable.
- `deleted_at` INTEGER nullable.

Never store provider secrets, raw webhook secrets or unrestricted public asset URLs in these tables.

## 4. Job state machine

Allowed transitions:
- `draft -> quoted`
- `quoted -> submitted`
- `submitted -> queued | processing | failed`
- `queued -> processing | failed | canceled`
- `processing -> succeeded | failed | review_required | canceled`
- `review_required -> succeeded | rejected`
- `succeeded -> deleted` (asset lifecycle only; job remains historically succeeded)
- Terminal states: succeeded, failed, canceled, rejected.

Provider events can arrive duplicated or out of order. Transition logic MUST:
- Verify signature over raw request bytes.
- Deduplicate by provider event ID.
- Check whether transition is valid from current state.
- Persist event and state atomically where possible.
- Never regress from terminal to non-terminal.
- Fetch provider status/result when event ordering is ambiguous.
- Avoid duplicate credit consumption.
- Reconcile cancellation and billing before releasing reserved credits.

## 5. Credit ledger invariants

- Ledger is append-only; do not edit/delete old entries to "fix" balances.
- A job can have at most one reservation and one final consumption.
- Reservation occurs before provider submission.
- If provider submission definitively fails before acceptance, release reservation.
- If provider accepts and later fails, reconcile provider billing and apply disclosed refund policy.
- Timeouts are not proof of failure or cancellation.
- Duplicate API requests with same idempotency key return the original job.
- Credit balance changes and ledger entries occur in one database transaction.
- All adjustments require a reason code and audit trail.

## 6. Provider adapter

Normalized interface:
```ts
interface ImageProviderAdapter {
  getPrice(input: NormalizedGenerationInput): Promise<ProviderQuote>;
  submit(input: NormalizedGenerationInput, idempotencyKey: string): Promise<ProviderSubmission>;
  getStatus(requestId: string): Promise<NormalizedProviderStatus>;
  cancel(requestId: string): Promise<ProviderCancelResult>;
  getResult(requestId: string): Promise<ProviderResult>;
  verifyWebhook(rawBody: ArrayBuffer, headers: Headers): Promise<VerifiedProviderEvent>;
}
```

Provider-specific request/response fields must be retained in a safe, versioned adapter layer. Never assume two providers have identical retry, cancellation, billing or retention behavior.

P0 uses one adapter. Do not add a second provider until the first integration has end-to-end tests and real usage.

## 7. Pricing and spend controls

- Fetch/verify current provider price for exact model, resolution and output count.
- Quote has a short expiry and binds to normalized parameters.
- Show estimated customer charge before job creation.
- Reserve credits before provider submission.
- Reconcile actual provider invoice/cost after completion.
- Set per-account daily/monthly limits and global provider spend cap.
- Provide a kill switch that blocks new jobs while allowing existing jobs to reconcile.
- Disable a model automatically if price data is missing/stale or margin floor is breached.
- Do not provide unlimited free generations.
- Never represent provider cost as the retail price.

## 8. Moderation and privacy

- Apply product policy and provider-required checks before submission.
- Validate uploaded reference images if P1 adds image-to-image.
- Do not offer tools to bypass provider safety controls.
- Keep outputs private by default.
- Use opaque R2 object keys and authorized, short-lived download access.
- Delete temporary source/output files according to a documented retention schedule.
- Do not log full prompts, reference image contents or output bytes by default.
- Provide account/job deletion behavior and communicate any provider-side retention that cannot be controlled.
- Public gallery is out of P0 scope.

## 9. UI specification

### Catalog
- Curated presets only.
- Each preset lists use case, supported model, output dimensions, expected cost and restrictions.
- Disable unavailable models rather than showing a fake working state.

### Generation form
- Prompt field with clear limits.
- Parameters constrained to provider-supported allowlist.
- Quote preview and explicit confirmation.
- Error state when quote cannot be retrieved.

### Job history
- State, preset, created time, output count and safe failure message.
- Retry creates a new job/quote; it does not mutate a terminal job.
- Download only when asset is ready and authorized.
- Report output action.

### Billing/usage
- Available credits, reserved credits and consumed credits shown separately.
- Ledger/history export.
- Clear explanation of failure/cancellation/refund behavior.

## 10. Build sequence

1. Choose workflow and provider after validation.
2. Create catalog schema and provider adapter interface.
3. Implement live price retrieval and expiring quote.
4. Implement credit ledger and transactional reservation.
5. Implement one provider's async submission/status.
6. Implement webhook signature verification and dedupe.
7. Implement state machine and reconciliation worker.
8. Implement private R2 storage and authorized download.
9. Add moderation, rate limits and spend caps.
10. Build catalog, generation form, history and usage UI.
11. Run provider failure, duplicate webhook, retry and cost tests.
12. Pilot with a strict spend cap before public launch.

## 11. Acceptance tests

- Missing/stale price data blocks job creation.
- User sees quote before billable submission.
- Duplicate idempotency key creates one job and one reservation.
- Invalid webhook signature changes no job or ledger state.
- Duplicate webhook event changes no ledger balance.
- Out-of-order event cannot regress a terminal job.
- Provider timeout does not automatically refund until reconciled.
- One successful job consumes credits exactly once.
- Failed job follows the documented refund policy.
- User cannot download another account's output by guessing job or asset ID.
- R2 objects are private by default.
- Spend cap blocks new jobs and preserves existing reconciliation.
- Provider key never appears in browser bundle, response, logs or client error.
- Prompt/reference input rejected by moderation never reaches provider.
- Deleting an asset removes or schedules deletion of the corresponding R2 object.

## 12. Launch gates

- Target workflow and provider are selected.
- Current provider terms, pricing, retention and commercial-use terms are reviewed.
- Quote-to-invoice variance measured.
- Credit ledger passes idempotency and concurrency tests.
- Moderation and abuse response operational.
- Spend caps and kill switch tested.
- Refund/cancellation policy disclosed.
- Account/payment eligibility and applicable requirements reviewed before any paid feature is enabled.
