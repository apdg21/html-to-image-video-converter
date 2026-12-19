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

## Validation
- `node --check` equivalent (vm.Script) passed for both inline scripts; `node --input-type=module --check` passed for the Cloudflare Pages Function.
- Checked all `$('#id')` references exist in the markup, no duplicate IDs, balanced `<div>` tags.
- Browser checks: static export of template 01 settles `.badge`/`.main-text`/`.countdown`/`.cta` at `opacity: 1` with negative animation delays (PNG produced); animated GIF capture still renders frames; render-budget cases behave as expected; theme toggle flips and persists; video mode layout toggles without errors; sanitizer removes the tested bypass payloads while keeping normal links and `data:image/` sources.
- Please deploy to a staging Pages project and test representative HTML uploads, CSS animations, remote URLs, and all export types before replacing the live version.
