# ChartShot — Product Agent Instructions

Read root `/AGENT.md`, then `PRD.md`, `RESEARCH.md` and `IMPLEMENTATION-HANDOFF.md`.

## Mission
Provide a stable, constrained API that turns structured chart data into predictable image output for reports, emails and PDFs. Customer demand is unvalidated.

## P0 invariants
- MUST accept a constrained JSON schema, never arbitrary executable JavaScript.
- MUST ship SVG first; PNG/PDF are deferred until a safe renderer is proven in the target runtime.
- MUST keep public schema independent of renderer implementation.
- MUST use allowlisted chart types, themes and properties.
- MUST escape XML text/attributes and never emit script-capable SVG constructs.
- MUST hash API keys, support revocation and redact credentials from logs.
- MUST enforce body, points, dimensions, output and rate limits before expensive work.
- MUST define successful-render usage semantics and idempotency.

## Engineering rules
Use Worker + D1 only for control plane and bounded SVG rendering. Benchmark worst-case valid inputs against CPU and output budgets. If rendering requires an incompatible runtime, stop and submit a documented research request; do not smuggle in an unverified browser binary or arbitrary execution environment.

## Deferred scope
Async jobs, signed webhooks, MCP, PDF, PNG rasterization, arbitrary Chart.js configs and unlimited quotas are not P0.

## Research discipline
Competitor pricing is a dated snapshot. Recheck vendor terms and renderer compatibility before paid launch. A comparison page authored by a competitor is a lead, not independent proof.

## Completion report
Report schema/version, renderer version, output validation, security tests, measured latency/CPU, usage accounting and unresolved compatibility/cost questions.