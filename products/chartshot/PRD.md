# ChartShot — Product Requirements Document

**Status:** Discovery and technical feasibility specification.  
**Research:** [RESEARCH.md](RESEARCH.md)  
**Implementation contract:** [IMPLEMENTATION-HANDOFF.md](IMPLEMENTATION-HANDOFF.md)

## 1. Product definition

ChartShot is a developer-facing API that turns structured chart data into stable image output for email, PDFs, reports and other destinations where client-side JavaScript cannot run.

The initial differentiation hypothesis is a small, safe, typed schema with predictable output and clear limits—not merely another wrapper around Chart.js.

## 2. Job to be done

"When my product needs a chart in an email, PDF or report, I need a predictable image generated from structured data, so I can deliver a visual without running a browser in every destination."

## 3. P0 functional requirements

| ID | Requirement |
|---|---|
| CH-F-001 | Developer can create and revoke API keys. |
| CH-F-002 | API accepts POST JSON using a versioned constrained schema. |
| CH-F-003 | P0 supports bar, line, pie/doughnut and scatter. |
| CH-F-004 | P0 returns SVG only; PNG/PDF require a proven renderer. |
| CH-F-005 | Theme and chart properties are allowlisted. |
| CH-F-006 | API returns stable machine-readable validation errors. |
| CH-F-007 | API enforces request, point, dataset, dimension and output limits. |
| CH-F-008 | Successful render usage is recorded exactly once. |
| CH-F-009 | API key secrets are shown once, hashed at rest and revocable. |
| CH-F-010 | Dashboard shows keys, usage, recent errors and quickstart examples. |
| CH-F-011 | Playground previews a chart without exposing production secrets. |
| CH-F-012 | Logs include request ID and safe metadata, never raw API keys. |

## 4. P0 non-goals

No arbitrary JavaScript/Chart.js callback execution, async jobs, webhooks, MCP, PDF, PNG rasterization, custom plugins, unlimited quotas or full BI dashboard.

## 5. Reliability and security requirements

- Renderer must be deterministic for a given normalized input and renderer version.
- SVG output must escape XML and avoid scripts, event attributes, external references and `foreignObject`.
- Unknown schema fields are rejected.
- API key authentication is separate from dashboard sessions.
- Revocation takes effect immediately.
- Quota is checked before rendering.
- Failed renders are not counted as successful billable renders.
- Idempotency prevents duplicate usage on client retry.
- Worst-case valid request is benchmarked in the target Worker runtime.

## 6. Success metrics

Track successful renders, validation failures, p50/p95 latency, renderer CPU, output bytes, key revocation, usage per active key and repeat API calls. Business validation requires developers to integrate the API into recurring production workflows.

## 7. Launch gates

- SVG renderer supports all four P0 types.
- Malicious XML/XSS payloads are escaped or rejected.
- API key lifecycle and usage ledger pass tests.
- CPU/output budgets pass worst-case benchmark.
- At least a few developers integrate the API into real email/PDF/report workflows.
- Pricing is not finalized until render costs and repeat demand are measured.
