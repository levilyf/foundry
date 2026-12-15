# MiniPage — Architecture
A small editor app plus public page renderer. Separate private editor routes from public published content. Cache public pages carefully and invalidate on edits.
## Data sketch
users; pages(id, owner_id, slug, title, description, theme, published, updated_at); page_links(id, page_id, label, url, sort_order, enabled); daily_aggregates.
## Safety
Validate URL schemes, block unsafe destinations, protect against stored XSS, add abuse reporting and takedown workflow, rate-limit publishing and minimize analytics data.