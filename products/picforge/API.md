# PicForge — API sketch
POST /api/generations — create job after validation, moderation and quota reservation.
GET /api/generations/:id — get owned job status.
GET /api/generations — list owned jobs.
GET /api/usage — usage and remaining quota.
DELETE /api/assets/:id — delete owned asset.
Provider keys remain server-side. Use idempotency keys and never trust client-reported cost or payment status.