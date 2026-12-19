# Improvements applied

## Pass 1
- Added a visible reminder that browser rendering is approximate and output should be inspected.
- Added a pre-render pixel/frame budget to prevent high-resolution, long animations from allocating excessive memory.
- Sanitized imported HTML before it enters the preview frame: removes scripts, nested frames/embeds, inline event handlers, JavaScript URLs, and meta refresh. CSS animation and ordinary markup remain available; script-driven creative behavior is intentionally disabled.
- Added a clear note when imported content contains JavaScript.
- Enforced the 25 MB proxy limit against the actual response stream, not only Content-Length.

## Pass 2
- Static exports now freeze and settle CSS animations before snapshot: finite entrance animations jump to their end state, looping animations are parked at that same moment, so exported images no longer capture a half-faded frame. Animated GIF/MP4 capture reuses the same seek code path.
- Render budget now accounts for the quality scale (2x counts as 4x pixels), skips the check in video-audio mode (uses the source clip's own dimensions), does not multiply static-image+audio exports by frame count, and caps retained animation frames at 120M frame-pixels.
- Sanitizer hardening: URL checks normalize embedded control characters/whitespace before testing the scheme (`java\tscript:` etc.), `srcset` is screened, `data:` URLs are blocked on navigational attributes and non-image resources, `srcdoc` attributes are stripped, and SVG SMIL `set`/`animate` elements that rewrite `href`/`src`/event attributes are removed.
- Proxy (`/api/fetch`): only GET is accepted, trailing-dot hostnames (`localhost.`, `127.0.0.1.`) are normalized before the blocklist check, and a note recommends a rate-limiting rule plus `ALLOWED_HOSTS`.
- Upload tip now explains that relative paths inside uploaded files cannot be resolved; assets must be data URIs or absolute URLs.
- Redesigned the UI: dark-first theme system with a persisted dark/light toggle (localStorage key `hcv-theme`, dark default), refreshed cards, chips, primary buttons, inputs, progress bar, editor details, inline SVG icons, an empty-state hint in the preview stage, favicon, `color-scheme` meta, reduced-motion support and improved mobile layout. All element IDs, classes and behaviors are unchanged.

## Pass 3
- Video mode now supports overlay video clips ("Video overlays"): add one or more extra clips that play at the same time as the main video and are composited over it in the live preview and burned into the exported MP4/WebM.
- Each overlay has its own start/end on the finished (trimmed) timeline, position preset (full screen, center, four corners, four halves), size as % of canvas width, opacity, and canvas blend mode (Normal, Screen, Multiply, Overlay, Lighten, Darken, Difference, Add/glow). Overlays are muted; corner/center overlays preserve the clip's aspect ratio and use object-fit-style cover cropping for full/half-screen presets.
- Overlay timing is in finished-video seconds, so it follows the Trim & cut settings; "start = now" / "end = now" buttons mirror the text overlay controls. Loading a new main video clears overlays.
- Export syncs each overlay against the recorded output time in real time (drift-corrected), draws overlays beneath text overlays, and cleans up the export decoder elements afterwards. An overlay clip alone is now enough to allow an export (same as text or a trim).

## Validation
- `node --check` equivalent (vm.Script) passed for both inline scripts; `node --input-type=module --check` passed for the Cloudflare Pages Function.
- Checked all `$('#id')` references exist in the markup, no duplicate IDs, balanced `<div>` tags.
- Browser checks: static export of template 01 settles `.badge`/`.main-text`/`.countdown`/`.cta` at `opacity: 1` with negative animation delays (PNG produced); animated GIF capture still renders frames; render-budget cases behave as expected; theme toggle flips and persists; video mode layout toggles without errors; sanitizer removes the tested bypass payloads while keeping normal links and `data:image/` sources.
- Please deploy to a staging Pages project and test representative HTML uploads, CSS animations, remote URLs, and all export types before replacing the live version.

## Pass 3 validation
- Inline script syntax check passed; every `$('#id')` reference exists in markup, no duplicate IDs (81 referenced ids checked).
- Headless Chrome end-to-end test with generated 320x180 main clip and 160x90 overlay clip: main video + overlay load through the real file inputs; preview canvas shows the overlay at the computed rect (bottom-right, 35% width) with correct pixels; Difference blend + full-screen verified; timing window (hidden before start / after end, visible inside) verified; size and opacity inputs verified; start = now / end = now / Remove buttons verified; preview play/pause keeps overlay playback in lockstep with the main video; export with only an overlay clip produces a playable MP4 whose frames contain the burned-in overlay (red/green pixels at the expected spot, main frame intact elsewhere); loading a new main video clears overlays; video-mode layout has no horizontal overflow.
