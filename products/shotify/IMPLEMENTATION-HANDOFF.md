# Shotify — Implementation Handoff

**Status:** Proposed implementation contract. Product positioning remains unvalidated.  
**Read with:** `AGENT.md`, `PRD.md`, `RESEARCH.md`, portfolio `AGENT.md`, security standard and Cloudflare baseline.

## 1. Scope and invariant

P0 is a browser-local editor for turning a software UI screenshot into a polished product-update visual. Source image bytes MUST remain in the browser. P0 MUST NOT upload images, require an account, call AI inference, or store projects on a server.

The core output is a raster image, not a screenshot of the editor DOM. Preview and export MUST use the same normalized composition model and renderer.

## 2. User workflow

1. User opens editor; empty state offers paste, drag/drop, file picker and sample.
2. Browser decodes the image and checks format, dimensions and pixel budget.
3. User selects one composition: `clean`, `release-card`, `before-after` or `social-update`.
4. User adjusts crop, padding, background, radius, shadow, typography, accent and optional text.
5. User previews at viewport scale.
6. User selects output format/dimensions and exports.
7. User can duplicate/reset composition or save a local preset.

No upload occurs at any point in this flow.

## 3. Data model

Use a versioned JSON document. The document is the source of truth; React controls are projections of it.

```ts
type ShotifyDocumentV1 = {
  schemaVersion: 1;
  composition: "clean" | "release-card" | "before-after" | "social-update";
  source: { width: number; height: number; mimeType: "image/png" | "image/jpeg" | "image/webp" };
  canvas: { width: number; height: number; background: { kind: "solid" | "gradient"; colors: string[]; angleDeg?: number } };
  screenshot: { x: number; y: number; width: number; height: number; fit: "contain" | "cover"; radius: number; shadow: "none" | "soft" | "strong" };
  text?: { title?: string; subtitle?: string; accentColor?: string; align?: "left" | "center" };
  brand?: { logoDataUrl?: string; colors: string[]; fontFamily: "system" | "inter" | "serif" };
};
```

Validation:
- Reject unknown schema versions.
- Clamp numeric values to documented bounds.
- Never trust imported JSON or local preset values.
- Do not persist source image bytes in localStorage; only store small preset configuration.
- Do not store data URLs containing images in analytics or error logs.

## 4. UI specification

### Editor
- Header: product name, undo, redo, reset, export.
- Main: canvas preview with checker/neutral stage background.
- Inspector: composition, layout, background, screenshot, typography, brand, export.
- Mobile: inspector becomes bottom sheet or tabbed panel; canvas remains usable without horizontal scrolling.

### Required states
- Empty: import action and sample.
- Decoding: visible progress.
- Ready: preview and controls.
- Unsupported: supported-format explanation.
- Too large: explain pixel budget and offer user-side resize.
- Exporting: disable duplicate export and show progress.
- Export failed: preserve all settings and allow retry.

### Accessibility
- All controls keyboard reachable and labeled.
- Numeric controls have text inputs or stepper alternatives to sliders.
- Focus remains visible.
- Respect reduced-motion.
- Color is never the only indicator of selected state.

## 5. Rendering contract

Implement a pure renderer:
`renderComposition(ctx, document, imageBitmap, outputScale)`.

- Preview uses a lower scale but identical geometry.
- Export uses explicit pixel dimensions, not CSS dimensions.
- Canvas must be cleared before each render.
- Image decode errors must not crash the editor.
- Font loading must complete before export; if unavailable, use a deterministic fallback.
- Avoid tainted canvas: do not load arbitrary remote images in P0.
- Use `toBlob` rather than large base64 strings.
- Enforce a decoded pixel budget; initial cap is a provisional implementation constant and must be benchmarked on low-memory mobile devices before launch.

## 6. API and persistence

P0 has no backend API and no account. Do not add Cloudflare Worker, D1 or R2 solely to satisfy a generic architecture template.

Optional local preset interface:
- `GET local presets`
- `PUT local preset`
- `DELETE local preset`

Use browser storage only for small versioned JSON presets. Handle quota errors and provide export/import of preset JSON. Cloud sync is P1 and requires an explicit privacy design.

## 7. Testable acceptance criteria

- Given a valid PNG/JPEG/WebP, when imported, then a preview appears without a network upload.
- Given any of the four compositions, when exported at a requested size, then the file has exact requested pixel dimensions.
- Given a source image larger than the decoded pixel cap, when imported, then a clear error appears without freezing the tab.
- Given a user changes composition settings, when preview updates, then export uses the same settings and geometry.
- Given browser storage is unavailable/full, when saving a preset, then the current composition remains usable and the user receives a clear message.
- Given a source image contains sensitive-looking text, then no image bytes or extracted text are sent to analytics or remote services.
- Given unsupported SVG input, then it is rejected in P0 rather than inserted as executable markup.

## 8. Build sequence

1. Scaffold Vite/React/TypeScript app and quality scripts.
2. Implement import/paste/drop and decode/error states.
3. Define and validate versioned composition document.
4. Implement renderer and exact-size PNG export.
5. Implement four compositions.
6. Implement controls and undo/redo history.
7. Add WebP export where supported; report unsupported browser behavior.
8. Add local preset save/import/export.
9. Run mobile performance and cross-browser tests.
10. Deploy static app only after acceptance checks pass.

## 9. Test matrix

- Formats: PNG, JPEG, WebP; malformed and unsupported file.
- Dimensions: tiny, normal, very large, extreme aspect ratios.
- Browser: Chromium Android, Firefox, Safari/WebKit where available.
- Export: exact dimensions, transparent/solid background behavior, text/font loading.
- UX: keyboard-only, narrow viewport, reduced motion, zoom.
- Reliability: storage quota, decode rejection, export failure, tab refresh.
- Privacy: inspect network requests; no source image upload or telemetry payload.

## 10. Launch gates

- Four compositions have polished output, not placeholder templates.
- Export dimensions verified from generated file metadata.
- Low-memory mobile test passes.
- Network inspection confirms no source upload.
- Privacy notice explains local processing.
- User tests show repeated product-update use; otherwise do not build paid team/cloud features.
