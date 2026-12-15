# Shotify — Product Agent Instructions

Read root `/AGENT.md`, then `PRD.md`, `RESEARCH.md` and `IMPLEMENTATION-HANDOFF.md` before coding.

## Mission
Help software teams turn real UI screenshots into consistent product-update visuals. This positioning is a hypothesis, not validated demand.

## P0 invariants
- MUST process source screenshots locally in the browser.
- MUST NOT upload screenshots or send their contents to analytics.
- MUST render export files from a normalized composition document, not by capturing the preview DOM.
- MUST enforce image decode/pixel limits and preserve editor state on errors.
- MUST support clean, release-card, before-after and social-update compositions.
- MUST NOT add AI inference, cloud project storage, remote background removal or team billing in P0.

## Engineering rules
Use a versioned composition document and pure renderer. Keep preview and export geometry consistent. Use explicit output dimensions and `toBlob`; avoid base64 copies of large images. Treat imported files and preset JSON as untrusted. Keep P0 static-hosted; do not add Worker/D1/R2 without a real requirement.

## Research discipline
Competitor features and Pika pricing in `RESEARCH.md` are dated vendor statements, not demand evidence. Validate the recurring release-update workflow before adding paid features.

## Completion report
List files changed, actual tests, export dimensions verified, mobile/browser coverage, network inspection confirming no image upload, remaining gaps and next step.