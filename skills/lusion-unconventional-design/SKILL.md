---
name: lusion-unconventional-design
description: >-
  Use this skill when designing or building Lusion-inspired unconventional,
  anti-template web layouts, transparent corner-pinned HUD navigation,
  floating tilted bento menu drawers, monumental optical-hang typography
  layered over 3D WebGL geometry, mirror-symmetric morphing buttons,
  architectural crosshair framing, scroll-through page/section chaining,
  dynamic polarity theming, or theatrical preloader handoffs — including
  strict adaptation rules for Safe & Sure Projects ("The Invisible Plant").
---

# Lusion Unconventional Design Language

Translate Lusion's (`https://lusion.co`) spatial, anti-template design language into disciplined Next.js + Tailwind CSS v4 + GSAP interfaces — and adapt it cleanly for Safe & Sure Projects without violating project design bans.

## Core Thesis: Spatial Cinema Over Web Templates

Lusion abandons conventional SaaS header bars, uniform card grids, and static page cuts in favor of seven deliberate structural moves observed live on `https://lusion.co`:

1. **Transparent Corner-Pinned HUD (Zero Navbar):** `#header` has `pointer-events: none` and zero background bar. Only corner-pinned interactive pills (brand mark left; sound visualizer + primary CTA + menu toggle right; contextual `← BACK` center) float over live DOM and WebGL scenes.
2. **Floating 3-Card Bento Menu Drawer (Not a Fullscreen Curtain):** Clicking `MENU` reveals 3 discrete stacked cards (`310px` wide) in the top-right over a half-screen directional scrim, entering with staggered upward translation + subtle `-3.5deg` tilt settle (`cubic-bezier(0.4, 0, 0.1, 1)`).
3. **3D Geometry Threading Behind Monumental Type:** Thick WebGL spline tubes (`line_reel.buf`, `line_goal.buf`, `line_capability.buf`) and curl-noise particle fields weave *behind* oversized (`8vw`–`12vw`) tightly tracked display headlines (`line-height: 0.9`–`1.0`, `letter-spacing: -0.02em`) with negative optical left-margin hangs (`-0.03em` to `-0.07em`).
4. **Architectural Crosshair Registration (`+`):** Rows of 4–5 evenly spaced `+` registration markers frame viewports, midlines, and footer docks like print crop marks or camera viewfinders.
5. **Mirror-Symmetric Morphing Controls:** Primary pills (`• OUR APPROACH` vs `LET'S TALK •`) swap dot-for-arrow from opposite ends while flooding hover color; `MENU ••` rotates its two dots 90° into `CLOSE :`; menu links roll dual-layer text vertically inside `overflow: hidden`.
6. **Dynamic Polarity & Route-Level Theming:** Root state classes (`is-white-bg`, `is-black-bg`, `is-blue-bg`, `.is-project-details-active`) recolor persistent HUD chrome smoothly (`0.25s`–`0.5s`) to match shifting 3D worlds or individual case-study palettes.
7. **Scroll-as-Continuous-World:** Preloader odometer digits hand off straight into the hero; case studies turn vertical wheel input into horizontal gallery travel bleeding off the right edge; the footer (`KEEP SCROLLING TO LEARN MORE`) fills a progress bar and chains straight into the next route.

## 5-Step Design & Implementation Workflow

### Step 1: Establish the 12-Column Fluid Spatial Grid & Negative Space Budget
- Use a fluid 12-column CSS grid (`column-gap: 2vw`, fluid `clamp()` outer margins) collapsing to 6 columns on tablet and 4 on mobile.
- Enforce **one focal point per viewport**: place display type in calm zones with generous asymmetry (e.g., headline columns `1–7`, editorial body columns `8–12` dropped lower) and let 3D scenes bleed edge to edge.
- Use consistent framed media geometry (`border-radius` token, cleanly cropped media) rather than arbitrary card shadows or SaaS gradients.

### Step 2: Build the Corner-Pinned HUD & Floating Bento Menu Drawer
- Mount `#header` fixed (`z-index: var(--z-nav)`, `pointer-events: none`) with `pointer-events: auto` only on interactive buttons.
- Auto-hide or compact the HUD smoothly on downward scroll and restore on upward scroll so reading/viewing stays unobstructed.
- Replace bloated navigation bars with a `MENU` trigger that opens a staggered 3-panel floating bento stack (Navigation links, Secondary action/newsletter or credentials, Lab/Telemetric deep-link) over a directional gradient scrim.

### Step 3: Layer Monumental Optical-Hang Type Over WebGL
- Scale display titles fluidly (`clamp()`), keep leading tight (`0.90–1.00`), and hang oversized initial glyphs slightly left (`margin-left: -0.03em` to `-0.07em`) so vertical edges align optically.
- When DOM headlines sit in front of moving WebGL geometry or splines, guarantee WCAG AA luminance separation using controlled background scrims, calm camera zones, or `backdrop`/vignette contrast control.

### Step 4: Choreograph Theatrical Handoffs & Tactile Micro-Interactions
- **Preloader → Hero:** Treat loading as Act 0 — animate the brand mark or odometer cleanly, then fly/morph the mark directly into its top-left header slot (e.g., GSAP `Flip`) while revealing the hero behind it.
- **Buttons & Links:** Implement crisp slot-roll text (`overflow: hidden` dual layer), dot-to-arrow morphs, or `DrawSVG` frame-charge borders (`cubic-bezier(0.16, 1, 0.3, 1)` or `--ease-signal`).
- **Continuous Section/Page Chaining:** Use scroll-scrubbed aperture openings or footer scroll-continuation docks to eliminate jarring hard cuts.

### Step 5: Apply the Safe & Sure Projects (*The Invisible Plant*) Adaptation Contract
Before applying any Lusion pattern inside this workspace, translate every raw token against `relavent_information/CLAUDE.md`, `docs/04-design-system.md`, and `brand/tokens/tokens.css`:

| Dimension | Raw Lusion (`lusion.co`) | Safe & Sure Adaptation (Mandatory) |
|---|---|---|
| **Palette & Polarity** | `#f0f1fa` off-white, `#000` black, `#1a2ffb` cobalt, `#c1ff00` lime, `#ff4c41` red, `#8832f7` purple | **Rich green-black space:** `--ss-abyss` (`#06120C`), `--ss-forest-950..600`, `--ss-void` (`#030806`), `--ss-white` (`#F4F7F5`), `--ss-signal` (`#4DFF9A`), `--ss-signal-soft` (`#8CFFC0`), `--ss-spark` (`#C6FF4D` peak only). **No flat `#000`, no light-theme washout, no cobalt/purple/stickers.** |
| **Typography** | `Aeonik` + `IBMPlexMono` + `LusionMono` pixel glyphs | `--font-display` (`Cindie 2` / `Michroma`) for **large display only** (`--step-display-m`+); `--font-sans` (`Inter` / `Inter Display` with `font-feature-settings: "tnum"`) for **everything else**. **HARD BAN on monospace subtext or tiny mono labels.** |
| **Brand Logos & Marquees** | 3 infinite opposing logo marquee rows on About | **BANNED:** Zero marquees, tickers, or looping horizontal text. Render credentials (`Siemens`, `Schneider`, `Mettler Toledo`) in a calm static monochrome grid. |
| **Hover & Text Motion** | 4× glyph-duplicated hover wave, whimsical emojis/stickers | **BANNED:** Zero random character scrambles, zero bouncy springs, zero decorative em-dashes (`—`). Use `Energise`, `Lock-in`, `Acquire`, `Trace`, and `Index charge` with `--ease-signal` / `--ease-out-expo`. |
| **HUD Crosshairs & Chrome** | Typed `+` symbols, `[[ 001 ]]`, sound on/off bars | **Drawn SVG** registration marks (`1.25px` stroke, `--ss-line-strong`) and meaningful probe readouts in `Inter tnum` only next to live media/telemetric zones. Sound is **off by default**. |

## Detailed References

Read these on demand when designing layouts, tokens, or UI components:
- [Lusion Live Design System & Typography Audit](./references/lusion-design-system-audit.md) — Exact computed CSS values, `:root` hexes, grid dimensions, polarity classes, and component teardowns from `https://lusion.co`.
- [Unconventional UI Patterns & Safe & Sure Adaptation Recipes](./references/unconventional-patterns-and-safe-sure-adaptation.md) — Production CSS / Tailwind v4 / React + GSAP implementations mapped directly to `brand/tokens/tokens.css`, plus the Do/Don't compliance matrix.

## Verification Checklist

- [ ] **Token Purity:** Zero hard-coded Lusion hexes (`#f0f1fa`, `#1a2ffb`) or `IBMPlexMono`/`LusionMono` references in Safe & Sure code; all tokens come from `tokens.css`.
- [ ] **Zero Banned Patterns:** No marquees/tickers, no monospace subtext below display sizes, no decorative em-dashes, no bouncy spring curves, no corner micro-label clutter.
- [ ] **Contrast & Focus:** All text over WebGL passes WCAG AA contrast (`>= --ss-white-80` on `--ss-abyss` or scrim); keyboard `:focus-visible` mirrors hover states.
- [ ] **Reduced Motion & Responsive:** Verified at `1440×900` and `390×844` (12→6→4 columns) with `@media (prefers-reduced-motion: reduce)` flattening motion cleanly.
