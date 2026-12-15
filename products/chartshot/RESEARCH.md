# ChartShot — Market, Competitor and Product Research

**Checked:** 2026-12-15  
**Status:** Dated desk research; no customer interviews or paid-demand validation.  
**Category:** Chart rendering API and developer-facing chart image service.

## 1. Executive finding

ChartShot is technically feasible but enters a mature, crowded API category. QuickChart already supports Chart.js configuration and image formats; Chart-Output markets itself to production pipelines and AI agents with an OpenAPI spec, SDK, MCP server, async rendering and signed webhooks. A thin wrapper around an existing renderer is not enough to win.

Recommended hypothesis: **ChartShot is the easiest, predictable chart-image API for SaaS builders who need reliable branded charts in places where JavaScript cannot run**—emails, PDFs, invoices, reports, transactional messages and generated documents.

The wedge should be excellent defaults, a small strict JSON schema, reproducible output, transparent limits and safe rendering. Avoid a generic "AI makes charts" pitch unless user research shows this is the real buying trigger.

## 2. Customer and job hypothesis

Initial segment to test: small SaaS developers and automation builders who generate recurring reports, invoices, email summaries or customer-facing PDFs.

Job-to-be-done:
"When my product needs to show customer data in an email, PDF or report, I need a chart image generated from a stable data contract, so I can deliver a clear visual without running a browser in every destination."

Trigger:
- A weekly/monthly report is generated.
- A transactional email needs a chart.
- A PDF or invoice includes usage/financial trends.
- A workflow automation needs a visual artifact.
- An AI agent needs to return a chart file or URL.

Current alternatives:
- QuickChart hosted API or self-hosted instance.
- Chart-Output API.
- Image-Charts.
- Chart.js/ECharts rendered in a browser/server.
- Python Matplotlib/Plotly export.
- Static image generated manually.
- Text/table only.

## 3. Competitor evidence

### QuickChart

Sources:
- [Official pricing](https://quickchart.io/pricing/)
- [Official documentation](https://quickchart.io/documentation/)

Checked 2026-12-15. Public pricing page showed:
- Community: $0/month, AGPLv3 license, rate-limited, charts and QR codes, no watermark.
- Professional: $40/month, commercial usage, 10,000 images/month and 50,000 short URLs/month, no rate limits.
- Enterprise: custom, unlimited charts/short URLs, dedicated cluster and SLA.
- The API accepts Chart.js configurations through GET URLs or POST; parameters include dimensions, device pixel ratio, background, Chart.js version and output format.
- Docs list PNG, JPG, WebP, SVG, PDF and base64 output options.
- QuickChart highlights that self-hosting requires sandboxing arbitrary JavaScript, managing memory/concurrency and maintaining rendering dependencies.

Implication: the core chart-image API and common formats are already well served. Self-hosting also has non-trivial security and maintenance costs.

### Chart-Output

Sources:
- [Official product/pricing page](https://www.chart-output.com/)
- [Enterprise information](https://www.chart-output.com/enterprise)

Checked 2026-12-15. Public page showed:
- Free: 500 renders/month, 25 AI renders, PNG/SVG/PDF, OpenAPI 3.1 spec and SDK.
- Starter: $29/month for 10,000 renders.
- Pro: $99/month for 50,000 renders, async batch rendering, HMAC-signed webhooks, signed CDN URLs and per-key analytics.
- Marketing explicitly targets LLM/agent workflows and provides an MCP server.
- Enterprise page describes async jobs and signed webhooks on all plans, while the main pricing page describes async as a Pro feature. Treat this as a vendor-page inconsistency; verify current plan behavior before relying on it.

Implication: "chart API for AI agents" is already claimed by a direct competitor. Do not use that as ChartShot's only differentiator.

### Image-Charts comparison

Source: [Image-Charts 2026 comparison](https://www.image-charts.com/chart-image-api-comparison), checked 2026-12-15.

This is a competitor-authored comparison, so treat it as a discovery source rather than neutral evidence. It reports multiple providers with free tiers and paid plans ranging from low monthly prices to enterprise plans. It compares Chart.js input, output formats, signed URLs, MCP integrations and self-hosting. The exact claims must be verified against each vendor's own pricing/docs before a purchasing decision.

### Competitor comparison

| Dimension | QuickChart | Chart-Output | ChartShot opportunity |
|---|---|---|---|
| Chart.js input | Yes | Yes | A strict simpler schema may reduce setup friction |
| Common image formats | PNG/JPEG/WebP/SVG/PDF | PNG/SVG/WebP/PDF | Prioritize deterministic PNG/SVG first |
| Async jobs/webhooks | Available through hosted service patterns; verify plan | Explicit async/webhook product | Build only if customer workflow needs it |
| Agent/MCP positioning | Not primary on pricing page | Explicit MCP/agent positioning | Not a defensible wedge alone |
| Self-hosting | Open-source Community under AGPLv3 | Not established by reviewed pages | Avoid competing on self-hosting initially |
| Pricing | Free community; $40 Pro | Free; $29 Starter; $99 Pro | Transparent predictable quota/cost may help |
| Renderer complexity | Vendor documents sandbox/concurrency concerns | Hosted rendering | Treat arbitrary renderer config as untrusted code |

## 4. Product positioning hypothesis

"Reliable chart images from a small, typed JSON contract—ready for email, PDFs and product reports."

Possible differentiators:
1. A smaller stable schema for common chart types, not a full arbitrary JavaScript runtime.
2. Deterministic visual themes and brand tokens.
3. Strict input validation with actionable field-level errors.
4. Stable API versions and reproducible output.
5. Signed, expiring or immutable output URLs with explicit cache semantics.
6. Good examples for email, PDF, report and automation use cases.
7. Honest limits and predictable billing.

## 5. MVP recommendation

### P0
- API key creation/revocation.
- POST endpoint for chart render.
- Chart types: bar, line, pie/doughnut and scatter.
- Strict JSON schema: labels, datasets, title, axis labels, legend, dimensions, theme, output format.
- PNG and SVG output initially; add PDF only after font/render tests.
- Two or three built-in themes with documented typography/color tokens.
- Synchronous rendering for small requests.
- Usage counter and per-key quota.
- Dashboard showing API keys, usage, recent renders and errors.
- Request validation and stable error envelope.
- Example integrations in cURL, JavaScript/TypeScript and Python.

### P1
- Async jobs and signed webhooks.
- Brand themes.
- Saved chart templates.
- Signed URLs and cache controls.
- PDF output.
- Batch rendering.
- MCP tool only after the HTTP API and schemas are stable.

### Non-goals
- Arbitrary JavaScript chart config execution.
- Spreadsheet product.
- Full BI dashboard.
- Live collaborative chart editor.
- AI-generated analytics narratives.
- Unlimited rendering on a free plan.

## 6. API and rendering architecture

### Critical design decision

Do not execute user-supplied JavaScript, functions, plugin code or arbitrary Chart.js callbacks in the renderer. Accept a constrained JSON schema and translate it into known-safe renderer options.

A possible internal pipeline:
1. Parse bounded JSON body.
2. Validate schema and reject unknown executable fields.
3. Normalize data and dimensions.
4. Resolve theme tokens from an allowlisted theme registry.
5. Render through a maintained library in a bounded isolated environment.
6. Validate output type and byte size.
7. Return image bytes or store an immutable artifact.
8. Record usage only after the defined billable success point.

The exact renderer is an open technical research question. Do not assume a browser binary, native canvas package or arbitrary Node package runs inside Cloudflare Workers. Benchmark a minimal proof-of-concept before locking the architecture.

### Suggested first architecture

- React/Vite dashboard as static assets.
- Cloudflare Worker as API/control plane.
- D1 for users, API keys, quotas, render metadata and usage ledger.
- Renderer adapter interface, initially backed by an external compatible rendering service or a separately deployed rendering runtime if Workers compatibility cannot be proven.
- R2 for immutable rendered artifacts only if persistence/CDN delivery is required.
- Queue only for async rendering in P1.

The renderer must be an explicit replaceable boundary. Keep the public ChartShot schema independent from any vendor-specific request format.

## 7. API contract requirements

Suggested initial endpoint:

`POST /v1/charts`

Request example:
```json
{
  "type": "bar",
  "title": "Monthly signups",
  "labels": ["Jan", "Feb", "Mar"],
  "datasets": [
    { "label": "Signups", "data": [120, 168, 143] }
  ],
  "theme": "foundry-light",
  "size": { "width": 1200, "height": 675 },
  "format": "png"
}
```

Successful synchronous response:
- `200 OK`
- `Content-Type: image/png` (or image/svg+xml)
- `X-ChartShot-Request-Id`
- `X-ChartShot-Usage-Units`
- No HTML wrapper.

Validation failure:
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The chart request is invalid.",
    "request_id": "req_example",
    "details": [
      { "path": "datasets[0].data", "code": "LENGTH_MISMATCH", "message": "Data length must equal labels length." }
    ]
  }
}
```

Normative requirements:
- MUST use POST for non-trivial chart configs; GET must not expose API secrets or large data.
- MUST cap body bytes, labels, datasets, points, dimensions, render time and output bytes.
- MUST reject unsupported properties rather than silently execute/ignore callbacks.
- MUST return stable machine-readable error codes.
- MUST ensure API keys are hashed at rest and shown only once.
- MUST support key revocation and usage attribution.
- MUST enforce quotas server-side before starting expensive rendering.
- MUST distinguish accepted, rendered, failed and billable outcomes.
- MUST define retry/idempotency behavior before async jobs.

Initial limits are provisional until renderer benchmarks and cost tests are complete. Do not hardcode an arbitrary quota into public pricing.

## 8. Security and abuse risks

- Arbitrary JavaScript execution in chart configs can become code execution or resource exhaustion if renderer is unsafe.
- Large datasets and dimensions can exhaust CPU/memory.
- SVG can contain active content; sanitize or generate SVG only from safe primitives and verify output.
- Public render URLs can be abused for hotlinking and cost amplification.
- API keys can leak through browser bundles, URLs and logs.
- Render endpoints can be used for storage/bandwidth abuse.
- User-provided labels/titles can create XSS in dashboard previews if inserted unsafely.

Required controls:
- Strict schema and allowlisted properties.
- Renderer isolation and timeouts.
- Input and output size caps.
- API key hashing, scopes and revocation.
- Rate limits per key and IP.
- Spend/usage circuit breaker.
- No user-controlled URL fetching.
- Safe SVG generation and Content Security Policy for previews.
- Redacted logs.
- Artifact expiry and deletion policy.
- Abuse response and API-key suspension process.

## 9. Pricing and unit economics

Competitor published prices are not proof of ChartShot's willingness to pay. QuickChart's Professional page lists $40/month for 10,000 images; Chart-Output lists $29/month for 10,000 renders on Starter and $99/month for 50,000 on Pro. This is a broad anchor, but product scope and service guarantees differ.

Before pricing:
- Benchmark cost per successful render by chart type and output size.
- Include renderer compute, cold starts, retries, storage, bandwidth, logs, support and failed renders.
- Measure cache-hit rate and decide whether identical requests can share cached artifacts.
- Decide whether billing counts successful renders, accepted jobs or generated outputs.
- Stress-test one customer using the full quota.
- Define a global spend kill switch.

Do not promise a large free quota until abuse and rendering costs are bounded.

## 10. Validation plan

Interview 8–10 developers or automation builders who generate charts for emails, PDFs or reports. Ask them to show a real recent workflow and current code.

Record:
- Number of charts/month.
- Chart types and formats.
- Whether charts are personalized per customer.
- Current renderer and maintenance burden.
- Whether output must be stable or editable.
- Latency and uptime requirements.
- Current spend and engineering time.
- Whether API or SDK integration is a budgeted pain.

Build a concierge prototype that renders the same schema through two candidate renderers and compare output fidelity, latency, failure behavior and operating cost.

Pass signal: several users have recurring production workflows and at least two are willing to integrate a test API or pay for a pilot after the MVP exists. A star on GitHub or a waitlist signup is not proof of recurring API demand.

## 11. Open research

| ID | Question | Priority |
|---|---|---:|
| CH-R01 | Which customer segment has a recurring chart-image need and budget? | P0 |
| CH-R02 | Which renderer can run reliably within the chosen hosting model? | P0 |
| CH-R03 | What exact safe schema covers 80% of target use cases? | P0 |
| CH-R04 | Which SVG generation path is safe and deterministic? | P0 |
| CH-R05 | What is measured cost per render at 500, 10k and 50k monthly volume? | P0 |
| CH-R06 | Do users need persistent URLs, sync responses or async jobs? | P1 |
| CH-R07 | What are current competitor quotas and contract terms? | P1 |

## 12. Implementation decisions for Pi

- MUST accept a constrained JSON schema, not arbitrary executable JavaScript.
- MUST keep public schema independent from renderer vendor.
- MUST prove renderer compatibility and cost before committing architecture.
- MUST enforce request/data/dimension/time/output limits.
- MUST hash API keys and support revocation.
- MUST record a usage ledger with clear billable-event semantics.
- MUST make quota failures predictable and machine-readable.
- MUST sanitize or safely generate SVG.
- MUST NOT expose provider credentials in browser code.
- MUST NOT add async jobs, MCP or PDF until synchronous PNG/SVG path is proven.
- MUST mark pricing and customer demand as hypotheses until validated.

## 13. Sources

1. QuickChart, [Pricing](https://quickchart.io/pricing/), checked 2026-12-15.
2. QuickChart, [API documentation](https://quickchart.io/documentation/), checked 2026-12-15.
3. Chart-Output, [Official product and pricing](https://www.chart-output.com/), checked 2026-12-15.
4. Chart-Output, [Enterprise and async information](https://www.chart-output.com/enterprise), checked 2026-12-15.
5. Image-Charts, [Chart API comparison for 2026](https://www.image-charts.com/chart-image-api-comparison), checked 2026-12-15. Competitor-authored comparison; use only as a lead for further verification.

