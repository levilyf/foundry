# Shotify — Product Requirements Document

**Status:** Discovery specification; target segment and willingness to pay are unvalidated.  
**Research:** [RESEARCH.md](RESEARCH.md)  
**Implementation contract:** [IMPLEMENTATION-HANDOFF.md](IMPLEMENTATION-HANDOFF.md)

## 1. Product definition

Shotify turns real software UI screenshots into polished, consistent product-update visuals. The initial hypothesis is that solo builders and small SaaS teams need to package a shipped feature into release-note, changelog and social assets without opening a full design tool.

This is not a Canva replacement or a generic mockup catalog.

## 2. Job to be done

"When I ship a product improvement, I need to turn the real UI into a consistent update visual quickly, so I can explain what changed without spending time in a full design tool."

The job must be validated through interviews and observed repeat use before building paid/team features.

## 3. P0 functional requirements

| ID | Requirement |
|---|---|
| SH-F-001 | User can import by paste, file picker or drag/drop. |
| SH-F-002 | P0 supports PNG, JPEG and WebP input. |
| SH-F-003 | Source image remains local; no upload or remote image inference. |
| SH-F-004 | User can choose clean, release-card, before-after or social-update composition. |
| SH-F-005 | User can adjust crop, fit, padding, background, radius and shadow. |
| SH-F-006 | User can set title/subtitle, alignment and accent color. |
| SH-F-007 | User can export exact-size PNG and WebP where supported. |
| SH-F-008 | Preview and export use the same versioned composition model. |
| SH-F-009 | User can undo, redo and reset. |
| SH-F-010 | User can save/import small local presets. |
| SH-F-011 | Oversized/invalid images fail safely with actionable messages. |
| SH-F-012 | Editor works on mobile and desktop without horizontal overflow. |

## 4. P0 non-goals

No accounts, cloud projects, AI generation, remote background removal, video editor, 3D mockups, team billing, asset marketplace or generic freeform canvas.

## 5. UX and quality requirements

- Empty state includes import and sample.
- Editor includes canvas preview and structured inspector.
- Mobile inspector uses tabs/bottom sheet.
- Controls are keyboard-accessible and have visible focus.
- Exporting state prevents duplicate exports.
- Export failure preserves the document.
- Font loading completes before export or falls back deterministically.
- Source image bytes are never sent to analytics or logs.
- Output must be crisp at requested dimensions; preview CSS scale must not determine export resolution.

## 6. Success metrics

Measure imported-to-exported completion, time to first export, repeat sessions, exports per session, composition choice and mobile export failures. Do not set success thresholds before observing a baseline. The critical validation metric is repeat usage for real product updates, not raw signups.

## 7. Launch gates

- Four complete compositions.
- Exact export dimensions verified.
- Pixel-budget limits tested on low-memory mobile devices.
- Network inspection confirms no source upload.
- Keyboard and narrow-screen usability checked.
- At least a small cohort uses Shotify for multiple real product updates.
- Paid features are not built until repeat use and willingness to pay are demonstrated.
