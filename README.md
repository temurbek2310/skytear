# Sky Tear — Halden CRM Landing Page

A single-file SaaS landing page for **Halden**, a fictional sales CRM, built with plain CSS, vanilla JavaScript, and a hand-written WebGL torn-paper shader—with zero external JavaScript or CSS libraries.

## Overview

The page frames a full-width `1480px` white sheet on a `#bdbdbd` backdrop with `6px` white framing and pairs editorial typography (**Inter Tight** + **Newsreader** variable) with two interactive WebGL canvases:

1. **Hero Torn-Paper Sky**: On load, the cloudy daytime sky tears open in the center to reveal an old-master oil painting behind it, with a painted hand draped over the bottom torn edge. Moving or clicking across the sky rips open ragged paper holes that heal over time.
2. **Day-to-Night Tear Band**: Reuses the same WebGL shader in vertical split mode, tearing the daytime clouds along a slanted, noisy seam (~`60%` across) into a starry night sky—also interactive with the cursor.

## Features & Architecture

- **Zero-Dependency Single File**: All markup, styles, shader GLSL (`VERT_SRC` / `FRAG_SRC`), and interactive logic live in [`index.html`](index.html).
- **Custom WebGL Fragment Shader**:
  - Aspect-corrected height-`1` coordinate space so holes, hand proportions, and cursor tears scale consistently across any viewport.
  - Smooth-union signed distance field (`smax`, blend `0.045`) combining the irregular base hole (or slanted night split), live cursor circle (`0.075`), and up to `18` timed pointer/click tears.
  - Three-octave ragged edge noise (`13`, `42`, `120`), fibrous `#fbfaf6` torn-paper core (`0.007–0.023`), lifted-lip darkening (`13%`) with edge highlight, inner-hole rim shadow (`42%`), opposite-direction parallax + subtle sky flow/drift, and animated `±0.9%` film grain.
  - `IntersectionObserver` rendering gated to visible canvases, DPR capped at `1.5`, `prefers-reduced-motion` support, and a CSS/image fallback when WebGL is unavailable.
- **Interactive UI**:
  - Hero navigation bar with quarter-arc mark, animated menu drawer, and Sign In / Contact Sales modal.
  - Masked two-line serif headline reveals, 2×2 sprite-sheet overlapping avatars, and an infinite CSS logo marquee (`Orbita`, `Quillhub`, `Bascule`, `tessera`, `MONOROW`, `INTERLOCK`, `clove`).
  - Four-tab **Features** showcase (`Outreach`, `Automation`, `Analytics`, `Integrations`) with `4.2s` auto-advance (pauses on hover, stops on click), blur-and-drop copy transitions, pointer-reactive collage backdrop, and a 3D-tilting frosted glass weekly bar chart.
- **Responsive Design**: Adapts cleanly below `860px` (compact nav, stacked media-first features, narrowed logo cells) and `480px` (single-column feature list, `66%` chart card) with touch-drag tearing support.

## Local Preview

Because textures load via HTTPS with `crossOrigin="anonymous"`, serve the directory over a local HTTP server rather than `file://`:

```bash
# Using Node.js
npx serve .

# Or using Python
python -m http.server 8000
```

Then open the local URL in your browser.

## License

© 2026 Halden Labs
