# Shotify — Architecture
Prefer browser-local image processing so screenshots remain on the user's device. Keep canvas/rendering logic modular and deterministic. Backend/auth are optional until cloud projects or sync are justified.
## Data (only if cloud features are added)
users; projects(id, owner_id, settings, created_at); assets with explicit retention/deletion rules.
## Risks
Large image memory usage, mobile browser limits, export fidelity and privacy promises. Never claim local-only processing if any image is transmitted.