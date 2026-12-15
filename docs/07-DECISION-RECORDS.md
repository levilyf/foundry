# Decision records

## ADR-001: Independent product boundaries
**Status:** Accepted  
Each SaaS product owns its data, deployment and domain logic. This limits blast radius and permits independent iteration.

## ADR-002: Share only proven infrastructure
**Status:** Accepted  
Shared packages are extracted after repeated real use, not designed speculatively.

## ADR-003: Cloudflare-first deployment candidate
**Status:** Proposed  
Cloudflare Workers, D1, R2 and Queues are the preferred starting options, subject to verifying current platform constraints for each workload.

## ADR-004: One product at a time
**Status:** Accepted  
The portfolio is built sequentially to preserve focus and make validation meaningful.
