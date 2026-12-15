# QRStudio — Build plan

## Phase 0 — validate
1. 1
2. Validate target segment
3. 2
4. Build static QR generator
5. 3
6. Add authenticated library
7. 4
8. Add dynamic redirect with safe URL validation
9. 5
10. Add aggregate analytics
11. 6
12. Add abuse reporting and monitoring
13. 7
14. Test willingness to pay.

## Phase 1 — foundation
- Create app skeleton and environment example.
- Add validation, error handling and test setup.
- Add auth only where user-owned state requires it.

## Phase 2 — core vertical slice
- Build the primary user journey end-to-end.
- Include loading, empty, success and failure states.
- Persist only required data.
- Add server-side authorization and rate limits.

## Phase 3 — hardening
- Add edge-case tests and abuse protections.
- Verify mobile usability and accessibility.
- Add logs, metrics and operational alerts.
- Review privacy, deletion and retention.

## Phase 4 — release
- Deploy staging and smoke test.
- Review pricing/usage limits and support process.
- Release to a small cohort.
- Review activation, repeat use, costs and feedback before expanding scope.
