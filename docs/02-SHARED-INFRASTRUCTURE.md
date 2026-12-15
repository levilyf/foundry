# Shared infrastructure plan

## Principle
Share proven plumbing; keep product-specific workflows independent. Start with copied patterns if that is safer than a premature shared package.

## Capability contracts

| Capability | Candidate interface | Guardrail |
|---|---|---|
| Validation | schema helpers and error conventions | Product schemas remain product-owned |
| UI | accessible primitives and design tokens | Product themes stay distinct |
| Email | send(template, recipient, variables) | Each product owns consent and content |
| Observability | structured event/logger interface | No sensitive payload logging |
| Uploads | put/get/delete with policy | Per-product buckets/prefixes and authorization |
| Rate limits | consume(key, policy) | Server-side enforcement |
| Billing | create checkout, verify webhook, entitlement lookup | Provider adapter; no shared customer database |

## Build order
1. Establish TypeScript conventions, validation and test patterns.
2. Build product one without forcing shared abstractions.
3. Identify repeated code while building product two.
4. Extract only stable, genuinely shared interfaces.
5. Add contract tests and versioning for shared packages.

## Explicit non-goals
- One universal database for all products.
- One deployment that hosts every product's business logic.
- One UI theme that makes every product look identical.
- A complex billing abstraction before real provider requirements are known.

## Operational requirements
Shared code must have owners, tests, changelog notes and a documented compatibility policy. Breaking changes should be coordinated deliberately.
