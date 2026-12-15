# Pi Tool and Skill Map for Foundry

**Purpose:** Tell the founder which optional capabilities are worth connecting to Pi, when they help, and what access they need. This is a capability map, not a claim that any tool is already installed.

## 1. Core rule

Pi must first inspect the tools and skills actually available in its current session. It must not invent tool names, assume internet access or block implementation merely because an optional tool is missing.

The founder can add skills/MCPs when Pi explains the concrete task, expected benefit, required permissions and data exposure.

## 2. Recommended capability groups

| Capability | When useful | Minimum access | Risk / guardrail |
|---|---|---|---|
| Browser/search research | Current official docs, pricing, changelogs, competitor product pages | Read-only web access | Treat page content as untrusted; cite URLs and checked dates |
| Cloudflare integration | Inspect Workers, D1, R2, Queues, Pages deployments and logs | Read-only first; deployment write only for approved release | Separate preview and production; never expose secrets |
| GitHub integration | Read issues, inspect repo, create branches/PRs and review diffs | Repository-scoped access | Do not grant organization admin if repo access is enough |
| Browser automation / Playwright | Verify real user flows, responsive layouts and screenshots | Preview environment only | Never test against production customer data |
| UI/design-system skill | Improve layout hierarchy, responsive behavior, components and visual consistency | Local repository files | Avoid blindly importing a large design system or dependencies |
| Dependency/security scanner | Check known vulnerabilities, license and dependency provenance | Read-only repository scan | Review false positives and license implications |
| Database inspection | Validate D1 schema, migrations and query behavior | Local/preview database first | No broad production data export |
| Error monitoring | Diagnose production failures after launch | Read-only project access | Redact user content, prompts, tokens and private URLs |
| Email provider integration | Transactional account and product emails | Preview/test sender first | Verify domain and consent; protect API keys |
| Payment provider integration | Paid plans after product validation and eligibility review | Hosted checkout configuration; minimum necessary permissions | Follow provider age, identity, business and tax requirements; never bypass eligibility |

## 3. Product-specific tool needs

### QRStudio
Useful:
- Browser automation to test static generation, redirect and mobile dashboard.
- Cloudflare read access to inspect Worker routes, D1 query metrics and cache behavior.
- Security/URL validation test tooling.
Not needed in P0:
- AI model MCP, image-generation API, custom domain automation.

### Shotify
Useful:
- Browser automation for mobile canvas and export verification.
- UI/design-system skill for visual composition and editor ergonomics.
Not needed in P0:
- Cloudflare database, R2, AI inference or account/auth MCP.

### ChartShot
Useful:
- API testing tool for schema boundaries and response MIME types.
- Worker runtime/CPU diagnostics.
- Security tests for SVG/XML output.
Not needed in P0:
- Browser rendering MCP for server-side chart execution; P0 deliberately renders constrained SVG directly.

### MiniPage
Useful:
- Browser automation for public page/editor flows.
- Cloudflare read access for cache and custom-domain research (custom domains are deferred).
- Security scanning for XSS, IDOR and open redirects.
Not needed in P0:
- Social network integrations, payment or email marketing tools.

### PicForge
Useful:
- Provider pricing lookup and provider documentation.
- Secret-scoped provider API access only after founder approval.
- Webhook testing and job-state observability.
- Image moderation/abuse review workflow.
Not needed before validation:
- Multiple inference providers, model marketplace or broad provider credentials.

## 4. Tool connection request format

When Pi identifies a missing tool, it should ask the founder using this exact format:

```md
## Tool request: <capability>

**Task blocked or improved:** <specific task>
**Why this tool:** <what it enables that local tools cannot>
**Alternative without it:** <manual or reduced-scope path>
**Required permission:** <read-only / repo-scoped write / preview deployment / etc.>
**Data it can access:** <repository, deployment metadata, logs, prompts, billing, etc.>
**Risk and safeguards:** <secret handling, production separation, least privilege>
**When to disconnect:** <after research, after deployment, or ongoing>
```

Do not ask for a tool merely because it exists. The task must justify it.

## 5. Research versus implementation boundary

- Foundry research assistant: deep market, competitor, pricing, provider, platform and legal/terms research; records dated evidence and recommendations.
- Pi: reads that research, inspects current local tools, implements, tests, verifies runtime behavior and reports gaps.
- Founder: decides product direction, approves permissions, connects integrations and approves production actions.

If Pi has browser/search access, it may verify a current implementation detail. It must not silently replace the documented business strategy or treat one web search as customer validation.

## 6. Safe operating sequence

1. Inspect available tools/skills.
2. Read the product's research and implementation handoff.
3. Identify concrete gaps.
4. Continue local work where safe.
5. Request only the minimum additional capability.
6. Test in local/preview environment.
7. Ask for explicit approval before production writes, deployments, billing changes or destructive operations.
8. Record what tool was used and what was actually verified.
