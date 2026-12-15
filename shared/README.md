# Shared infrastructure

This directory describes candidate shared packages. It is intentionally not populated with speculative abstractions yet.

## Extraction checklist
- At least two products need the same capability.
- The behavior and interface are stable.
- Ownership and versioning are defined.
- Unit and contract tests exist.
- A failure in the package cannot silently cross product data boundaries.
- Product-specific configuration remains explicit.

Candidate packages: validation, UI primitives, email adapter, observability, uploads, rate limiting and billing interfaces.
