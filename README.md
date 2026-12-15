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
- Read the [Portfolio Decision and Validation Plan](docs/10-PORTFOLIO-DECISION-AND-VALIDATION.md) before choosing the next product to build.
- Choose a product and read its `AGENT.md`, `PRD.md`, `RESEARCH.md` and `IMPLEMENTATION-HANDOFF.md`.

## Product research and implementation contracts
- [QRStudio](products/qrstudio/RESEARCH.md) · [Implementation handoff](products/qrstudio/IMPLEMENTATION-HANDOFF.md)
- [Shotify](products/shotify/RESEARCH.md) · [Implementation handoff](products/shotify/IMPLEMENTATION-HANDOFF.md)
- [ChartShot](products/chartshot/RESEARCH.md) · [Implementation handoff](products/chartshot/IMPLEMENTATION-HANDOFF.md)
- [MiniPage](products/minipage/RESEARCH.md) · [Implementation handoff](products/minipage/IMPLEMENTATION-HANDOFF.md)
- [PicForge](products/picforge/RESEARCH.md) · [Implementation handoff](products/picforge/IMPLEMENTATION-HANDOFF.md)

## Agent operating model
The research assistant owns deep external research and records evidence, dates, confidence and decisions here. Pi owns implementation and verification. Pi must not invent missing market, competitor, platform or pricing facts; it should use available skills/MCPs when genuinely useful and request research when online access is unavailable. See [AGENT.md](AGENT.md) and [Research Standard](docs/08-RESEARCH-STANDARD.md).

## Core principle
Share stable engineering capabilities, not product identity or business logic. Each product should remain independently deployable, observable and understandable.

## Status
This repository is a research-backed portfolio blueprint, not five completed products. Product implementations should proceed one at a time after validation and completion of the relevant build plan.
