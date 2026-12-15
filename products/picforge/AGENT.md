# PicForge — Product Agent Instructions

Read root `/AGENT.md`, then `PRD.md`, `RESEARCH.md` and `IMPLEMENTATION-HANDOFF.md`.

## Mission
Provide a predictable image-generation workflow for one narrow customer job. Generic AI image generation is not a sufficient differentiator; demand and margins are unvalidated.

## P0 invariants
- One target workflow, one provider and a small model allowlist.
- Provider credentials remain server-side.
- Quote current model/parameter pricing and show customer cost before confirmation.
- Reserve credits transactionally before provider submission.
- Persist PicForge's own job state machine; provider state alone is not authoritative.
- Verify webhook signatures over raw bytes and deduplicate events.
- Credit ledger is append-only and idempotent.
- Reconcile provider billing before final consume/refund; timeout is not proof of failure.
- Enforce per-account spend caps and a global kill switch.
- Moderate prompts/inputs as required; never bypass provider safety controls or terms.
- Keep outputs private by default and provide deletion.

## Deferred scope
No public model marketplace, unlimited generations, user-hosted models, public gallery, batch generation or second provider until the first adapter and ledger are proven.

## Research discipline
Provider pricing is volatile and model-specific. Never hardcode a remembered price as current. Check provider terms, data retention, output rights and safety requirements before enabling a model.

## Completion report
Report provider/model/version, quote timestamp, state transitions, webhook verification, ledger reconciliation, actual cost variance, moderation tests, spend controls and unresolved terms.