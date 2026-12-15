# Reference architecture

## Recommended repository shape

```
foundry/
  AGENT.md
  docs/
  shared/
    README.md
    packages/
  products/
    qrstudio/
    shotify/
    chartshot/
    minipage/
    picforge/
  templates/
```

This is a target structure, not a requirement to create every package immediately.

## Deployment boundary
Each product should have its own frontend/API deployment, database, object-storage namespace, environment variables, domain and operational dashboards. A product outage must not take down unrelated products.

## Shared package boundary
Potential shared packages:
- `@foundry/validation`: reusable schema conventions and safe parsing helpers.
- `@foundry/ui`: accessible primitives and tokens, not a single forced product theme.
- `@foundry/email`: provider adapter and template conventions.
- `@foundry/observability`: structured logging and request correlation.
- `@foundry/billing`: provider-neutral interfaces only after billing needs are validated.
- `@foundry/uploads`: safe upload policy and storage adapter where genuinely reusable.

Do not publish or extract packages before there are at least two consumers and stable contracts.

## Data isolation
Each product owns its schema and database. Shared identity, if ever introduced, must be an explicit product decision with documented consent, authorization and data boundaries. Do not quietly create a central cross-product profile.

## API conventions
- Version public APIs when breaking changes become possible.
- Validate requests and responses.
- Use consistent error envelopes and request IDs.
- Enforce rate limits and quotas server-side.
- Document pagination, idempotency and retry behavior.
- Avoid leaking internal stack traces or provider credentials.

## Decision rule
Prefer the simplest architecture that meets the current reliability, security and cost requirements. Record decisions that are expensive to reverse in an ADR.
