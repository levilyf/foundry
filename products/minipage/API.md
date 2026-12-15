# MiniPage — API sketch
GET /p/:slug — public page.
POST /api/pages — create page.
GET /api/pages — list owned pages.
PATCH /api/pages/:id — update page.
DELETE /api/pages/:id — delete page.
POST /api/pages/:id/links — add link.
PATCH /api/links/:id — update/reorder link.
All editor endpoints require authentication and server-side ownership checks.