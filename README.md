# Foundry

Foundry is an independent software venture studio: one engineering foundation, multiple focused SaaS products.

## Initial portfolio
1. **QRStudio** — reliable QR creation, dynamic destinations and lightweight analytics.
2. **Shotify** — polished screenshot presentation and export.
3. **ChartShot** — chart rendering as a developer-friendly image API.
4. **MiniPage** — simple, customizable link pages.
5. **PicForge** — an image-generation workspace with transparent usage and cost controls.

## Start here
- Read [AGENT.md](AGENT.md) before making changes.
- Read [Portfolio overview](docs/00-PORTFOLIO-OVERVIEW.md).
- Read [Reference architecture](docs/01-REFERENCE-ARCHITECTURE.md) and [Shared infrastructure](docs/02-SHARED-INFRASTRUCTURE.md).
- Follow the [Research Standard](docs/08-RESEARCH-STANDARD.md) for evidence, decisions and AI-to-AI handoffs.
- Check the dated [Cloudflare Platform Baseline](docs/09-CLOUDFLARE-PLATFORM-BASELINE-2026-12-15.md); re-verify external facts before relying on them.
- Choose a product and follow its `products/<product>/AGENT.md`.

## Agent operating model
The research assistant owns deep external research and records evidence, dates, confidence and decisions here. Pi owns implementation and verification. Pi must not invent missing market, competitor, platform or pricing facts; it should use available skills/MCPs when genuinely useful and request research when online access is unavailable. See [AGENT.md](AGENT.md).

## Core principle
Share stable engineering capabilities, not product identity or business logic. Each product should remain independently deployable, observable and understandable.

## Status
This repository is the portfolio blueprint. Product implementations should be added incrementally after validating demand and completing the relevant build plan.
