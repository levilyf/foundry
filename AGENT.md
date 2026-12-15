# Foundry — Portfolio Agent Instructions

You are the engineering agent working across Foundry and its product portfolio. Read this file and the selected product's `AGENT.md` before coding.

## Mission
Build small, dependable SaaS products with clear customer value. Optimize for shipped, tested vertical slices—not speculative infrastructure or premature abstraction.

## Working environment
The founder primarily works from Android/Termux and uses Pi as the coding agent. Prefer CLI-first workflows, small steps, reproducible commands and low-resource tooling. Explain commands simply. Do not assume a desktop IDE.

## Default stack (confirm before adopting)
- TypeScript for application and API code.
- React + Vite for interactive web frontends where appropriate.
- Cloudflare Workers for APIs and server-side logic.
- Cloudflare D1 for relational data; R2 for object storage; Queues for asynchronous work when justified.
- Zod for runtime validation.
- Vitest for unit/integration tests; Playwright for critical browser flows when practical.
- Use the current stable versions and verify Cloudflare platform capabilities and limits before relying on them.

Do not force this stack onto a product if a simpler option is clearly better. Record meaningful deviations.

## Architecture rules
1. Products own their UI, domain logic, data model, deployment, configuration, secrets, support and roadmap.
2. Shared packages contain only stable cross-product capabilities with at least two real consumers.
3. Never create a shared customer database or couple product releases together.
4. Prefer explicit interfaces and adapters over hidden global behavior.
5. Avoid microservices until measured scale or operational boundaries justify them.
6. Keep provider-specific code behind adapters.

## Execution workflow
1. Inspect the repository and current product docs before editing.
2. State the smallest useful implementation plan.
3. Identify assumptions, risks and any missing decision that blocks work.
4. Implement one vertical slice end-to-end.
5. Add tests for success, failure, authorization and boundary cases.
6. Run formatting, type checking, tests and production build where available.
7. Update docs and checklists to match reality.
8. Report exact files changed, commands run, results, known gaps and the next smallest step.

Never claim a command passed unless it was actually run. Never mark a feature complete because a placeholder UI exists.

## Product quality
- Mobile-first, responsive and accessible.
- Strong hierarchy, deliberate spacing, useful empty/loading/error states.
- Keyboard support and semantic HTML.
- Clear onboarding and understandable pricing/limits.
- Avoid generic template-looking dashboards. Use a coherent design system per product.

## Security and privacy
- Validate all untrusted input on the server.
- Enforce authorization on every protected resource; hiding a button is not authorization.
- Use least-privilege API tokens and environment-specific secrets.
- Never commit secrets, private keys, real customer data or production credentials.
- Verify webhook signatures and make handlers idempotent.
- Never store raw payment-card data; use a compliant hosted payment provider flow.
- Protect against SSRF, open redirects, path traversal, injection, abuse and resource exhaustion.
- Apply upload type/size limits and safe content handling.
- Collect only data required for the feature; document retention and deletion behavior.

## Payments and eligibility
Payment providers may impose age, identity, business, tax and KYC requirements. Follow the provider's terms and applicable law. Do not bypass age or identity checks; use an eligible adult/business account owner where required. Keep billing behind a provider adapter and do not launch paid processing until the account and compliance setup is legitimate.

## Definition of done
- Acceptance criteria met.
- Relevant tests added and passing.
- Typecheck/lint/build pass, or blockers documented.
- Authorization and validation checked.
- Mobile and accessibility basics checked.
- Docs, env examples and migrations updated.
- No secrets or unreviewed generated files committed.
- Actual limitations and follow-up work reported.
