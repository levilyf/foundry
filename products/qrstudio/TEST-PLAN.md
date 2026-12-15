# QRStudio — Test plan

## Required coverage
Validate QR payloads and URL schemes; ownership checks; unique slug collisions; disabled/deleted redirects; redirect allow/deny policy; export validity; analytics aggregation; rate limits.

## General checks
- [ ] Input validation and boundary values.
- [ ] Authentication and authorization for every protected action.
- [ ] Error and retry behavior.
- [ ] Rate limits and resource limits.
- [ ] Mobile layout and keyboard accessibility.
- [ ] Data retention and deletion behavior.
- [ ] No secrets or sensitive payloads in logs.
- [ ] Production build and staging smoke test.

## Release gate
Do not call the product launch-ready until critical user flows pass, known security issues are addressed and operational ownership is clear.
