# PicForge — Architecture
Frontend submits a validated job to an API. API reserves quota and enqueues work. Worker calls a provider adapter, records actual cost, stores the output and updates job state. Keep retries bounded and idempotent.
## Data sketch
generation_jobs(id, owner_id, provider, model, prompt_metadata, status, cost_units, created_at); assets(id, owner_id, storage_key, retention_until); usage_ledger(id, owner_id, job_id, units, created_at).
## Safety and privacy
Apply moderation and provider policy checks, protect credentials, define retention/deletion, restrict file access and prevent unbounded spending.