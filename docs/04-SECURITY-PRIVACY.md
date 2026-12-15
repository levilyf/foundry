# Security and privacy baseline

## Authentication and authorization
- Use established authentication flows; do not invent cryptography.
- Check ownership and permissions server-side for every resource.
- Protect session cookies and sensitive actions.
- Provide account deletion and data export paths where required.

## Input and output
- Validate all request data.
- Escape untrusted content in HTML contexts.
- Sanitize SVG before serving or embedding it.
- Avoid unsafe dynamic code execution.
- Restrict URL schemes and validate redirect destinations.

## Uploads and external URLs
- Enforce content type, size and count limits.
- Do not trust file extensions or client MIME declarations.
- Store files outside executable paths.
- Prevent SSRF: restrict protocols, destinations, redirects and private-network access.
- Avoid fetching arbitrary URLs from user input unless there is a reviewed need.

## Billing and webhooks
- Use hosted checkout from a compliant provider.
- Verify webhook signatures.
- Make webhook processing idempotent.
- Reconcile subscription state from trusted provider events/API.
- Never store raw card data or trust client-reported payment success.

## Abuse and privacy
- Add quotas and rate limits to expensive or public endpoints.
- Provide abuse reporting and takedown processes for public content.
- Minimize personal data, set retention periods and document subprocessors.
- Do not log passwords, tokens, payment data or sensitive user content.
- Follow applicable privacy, consumer and tax obligations before launch.
