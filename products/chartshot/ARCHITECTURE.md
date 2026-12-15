# ChartShot — Architecture
Use a small authenticated API and isolated rendering module. Benchmark rendering options on the intended Cloudflare runtime before choosing. Do not assume browser automation or native dependencies are supported.
## Data sketch
api_keys(id, owner_id, hashed_key, created_at, revoked_at); usage_daily(owner_id, date, requests, render_units). Add render_jobs only if async rendering is required.
## Security
Hash API keys at rest, show secrets once, sanitize SVG, validate dimensions/config, cap complexity, enforce quotas server-side and prevent resource exhaustion.