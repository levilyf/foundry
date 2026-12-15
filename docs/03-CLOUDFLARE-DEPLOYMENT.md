# Cloudflare deployment guide

## Candidate services
- Workers: APIs and server-side application logic.
- Pages or Workers static assets: frontend delivery, depending on current Cloudflare recommendations.
- D1: relational application data.
- R2: user-generated files and generated assets.
- Queues: background tasks when asynchronous processing is necessary.
- Turnstile: bot friction where appropriate.

Verify current Cloudflare documentation, pricing, quotas, runtime compatibility and product availability before implementation. Platform features and limits change.

## Environments
Keep local, staging and production resources separate. Use separate databases, buckets, secrets and provider credentials. Never point local tests at production data.

## Release sequence
1. Run tests, typecheck and build.
2. Review migration and rollback implications.
3. Deploy to staging.
4. Run smoke tests on critical flows.
5. Promote to production.
6. Verify logs, error rates and core user journeys.

## D1 migrations
- Commit ordered migration files.
- Test migrations against a disposable database.
- Prefer additive changes before destructive changes.
- Back up important data before risky migrations.
- Document rollback or forward-fix strategy.

## Secrets
Use Cloudflare secret bindings or the platform's supported secret manager. Keep only non-secret placeholders in `.env.example`. Never paste production secrets into prompts, issues or commits.
