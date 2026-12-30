# Lusion Live Design System & Typography Audit (`https://lusion.co`)

Exact computed styles, `:root` CSS tokens, layout rules, and micro-interaction mechanics extracted live from `https://lusion.co` at `1440×900`.

---

## 1. Exact `:root` Color System & Dynamic Polarity

### Surface & Neutral Tokens
- `--color-off-white: #f0f1fa` — Signature cool lavender-tinted off-white primary editorial canvas (replaces sterile `#ffffff`).
- `--color-off-white-semi: rgba(240, 241, 250, .7)`
- `--color-white: #fff` — Elevated interactive pills (`• OUR APPROACH`, `← BACK`), bento menu cards, upper footer band.
- `--color-dark-white: #e4e6ef` — Resting background of the `MENU ••` pill.
- `--color-grey-blue: #2b2e3a` — Resting background of the `LET'S TALK •` dark slate pill.
- `--color-black: #000000` — Preloader, hero physics frame, 3D tunnel void, About crater & team sections, Cosmic CTA, `LABS ↗` bento card.

### High-Voltage Accents
- `--color-blue: #1a2ffb` — Signature electric cobalt: CTA hover flood, hero 3D crosses, 3D spline ribbon (`line_reel.buf`), cobalt corridor, About expertise canvas (`html.is-blue-bg`).
- `--header-color: #0016ec` / `--color-dark-blue: #071bdf`
- `--color-green: #c1ff00` — Acid lime tunnel lighting highlights.
- `--color-red: #ff4c41` / `--color-purple: #8832f7` / `--color-error: #e90000`

### Polarity Switching Rules
- Root `<html>` toggles state classes during scroll/navigation: `html.is-white-bg`, `html.is-black-bg`, `html.is-blue-bg`, `.is-project-details-active`.
- Header chrome transitions smoothly (`#header { transition: color .25s }`, `#header-logo { transition: color .5s }`), while the `LUSION` wordmark SVG carries `mix-blend-mode: exclusion` so it stays legible across overlapping scenes.
- **Per-Project Dynamic Theming (`/projects/oryzo_ai`):** Route metadata injects custom properties (`--project-details-text: #ffedd7`, `--project-details-highlight: #dc5000` over deep espresso `#140905`), even recoloring the persistent `LUSION` corner logo via `.is-project-details-active #header-logo`.

---

## 2. Exact Typography Scale & Loaded Webfonts (`font-display: block`)

| Role | Family | Weight | Computed / Fluid Size (`1440px`) | Line Height | Tracking & Optical Rules |
|---|---|---|---|---|---|
| **Preloader Odometer** | `Aeonik` | `400` | `clamp(7em, 8vw, 20em)` | `0.75em` | Vertical `1ch` strip per digit, `overflow: hidden` |
| **Manifesto Display (`#home-reel-title`)** | `Aeonik` | `400` | `10vw` (`144px`) | `1` (`144px`) | `-0.02em` (`-2.88px`), `left: -0.03em` optical hang |
| **Section Display (`#home-featured-title`)** | `Aeonik` | `400` | `8vw` (`115.2px`) | `0.9` (`103.68px`) | `-0.02em` (`-2.304px`), `margin-left: -0.07em` |
| **Case Study H1 (`#project-details-title`)** | `Aeonik` | `400` | `4.5em` (`72px`) | `0.95` (`68.4px`) | Tightly cropped vertical rhythm |
| **Hero H1 (`#home-hero-title`)** | `Aeonik` | `400` | `2.5vw` (`36px`) | `1.1` (`39.6px`) | Centered across `grid-column: 4 / span 5` |
| **Editorial Body (`#home-reel-desc`)** | `Aeonik` | `400` | `clamp(1rem, 1.5vw, 3rem)` (`21.6px`) | `1.4` (`30.24px`) | Sentence case, generous column breathing room |
| **Footer Links (`#footer-contact-address`)** | `Aeonik` | `400` | `18px` | `1.4` (`25.2px`) | Crisp tabular vertical stack |
| **Header & CTA Pills** | `Aeonik` | `500` | `14px`–`14.4px` (`clamp(.875rem, 1vw, 1.75rem)`) | `1.15` | `text-transform: uppercase`, wide tracking |
| **Micro Metadata & Side Lists** | `Aeonik` / `IBMPlexMono` | `400`–`500` | `12px` (`0.75em`) | `1.15` (`13.8px`) | `text-transform: uppercase` |
| **Custom Pixel Glyphs** | `LusionMono` | `400` | Display / Suit Icons | — | Geometric pixel blocks for `S/C/T/P` playing-card suits & team initials |

---

## 3. Spatial Grid & Anti-Template Compositional Rules

- **12-Column Fluid Grid:**
  ```css
  .section {
    display: grid;
    grid-template-columns: repeat(12, minmax(0, 1fr));
    column-gap: 2vw;
    padding: clamp(30px, 4vw, 50px) max(5vw, 40px);
  }
  /* Collapses to 6 columns below 812px */
  ```
- **Unified Corner Language:** `--global-border-radius: 20px` (`10px`–`15px` on mobile) across the Hero physics viewport, full-width Showreel frame, all Project cards, and horizontal Case Study panels.
- **Architectural Crosshairs (`+`):** Rows of 4–5 evenly spaced `+` markers (`--cross-size: clamp(.875rem, 1vw, 2rem)`) anchor hero bottom bars, showreel frames, cosmic CTA corners, and the bottom scroll-through dock.
- **Asymmetric Staggering:** Manifesto headlines indent line 2 rightward; `Featured Work` puts an `8vw` display title on the left and uppercase micro-copy far right; About pairs upright `Aeonik` statements with italicized emphasis inside the same sentence.

---

## 4. Unconventional UI Chrome & Component Teardowns

### A. Rolling Odometer Preloader (`#preloader`, `z-index: 200`)
- Solid `#000000` canvas; massive white counter pinned bottom-left (`height: 0.75em; line-height: 0.75em; overflow: hidden`).
- Each digit lives in a `1ch` vertical strip sliding vertically via `translateY`.
- On `html.is-ready`, preloader background turns transparent, `#canvas` becomes `display: block`, and header controls spring up from `scale(0)`.

### B. Transparent Corner-Pinned `#header`
- Full-width fixed overlay (`pointer-events: none`) with zero backdrop bar.
- Left: `LUSION` wordmark. Center (contextual): `← BACK` pill on `/projects/<slug>`. Right: 2D canvas Sound visualizer (`44.8×44.8px`) + `LET'S TALK •` pill + `MENU ••` pill.

### C. Floating 3-Card Bento Menu Drawer (`#header-menu`)
- Triggering `MENU ••` rotates its two horizontal dots `90deg` into `CLOSE :`.
- Spawns **3 stacked rounded (`10px`) floating cards (`310px` wide)** in the top-right over a half-screen scrim (`linear-gradient(270deg, #0b0b1280, #0b0b1200)`):
  1. White **Navigation card** (`HOME •`, `ABOUT US`, `PROJECTS`, `CONTACT`) — each link wraps `.header-menu-link-text` + `.header-menu-link-text-clone` in `overflow: hidden` for a vertical slot-roll + sliding `→` arrow on hover.
  2. White **Newsletter card** with `#f0f1fa` pill email input + submit arrow.
  3. Pitch-black **`LABS ↗` card** (`#000000` bg) spotlighting R&D (`labs.lusion.co`).
- Entrance choreography: staggered `--open-delay` animating from `translate3d(0, 7.75em, 0) rotate(-3.5deg)` (`0.5s cubic-bezier(.4, 0, .1, 1)`).

### D. Mirror-Symmetric Dot-to-Arrow Pill Morphs
- **Light Pill (`• OUR APPROACH` / `• LAUNCH PROJECT`):** `#ffffff` fill, `#000` text, soft elevation (`0 6px 10px #0000000a, 0 2px 4px #0000000a`), leading dot. On hover: background floods `#1a2ffb` (`cubic-bezier(.35, 0, 0, 1) .2s`), text turns `#fff` and shifts left, leading dot shrinks away, right arrow `→` slides in (`OUR APPROACH →`).
- **Dark Pill (`LET'S TALK •`):** `#2b2e3a` fill, `#fff` text, trailing dot. Exact mirror on hover: floods `#1a2ffb`, trailing dot disappears, text shifts right, left arrow slides in (`→ LET'S TALK`).

### E. Dual-Zone Footer & Scroll-Through Auto-Route Dock
- Upper `#ffffff` contact/newsletter/scroll-to-top (`↑`) zone sits above a full-bleed `#101114`/`#000000` dock (`KEEP SCROLLING TO LEARN MORE` / oversized `ABOUT US` / `NEXT PAGE ────── →` live progress bar + 5 white `+` crosshairs). Scrolling past the end fills the bar and auto-navigates to the next page.

### F. Horizontal-Scroll Case Study & Playing-Card Expertise
- Case studies (`/projects/oryzo_ai`) map vertical wheel scroll to horizontal motion (`SCROLL TO EXPLORE »`), pinning left-side metadata while full-height `20px`-radius panels bleed past the right viewport edge.
- About `AREA OF EXPERTISE` (`#1a2ffb`) renders 4 capability pillars (`STRATEGY`, `CREATIVE`, `TECH`, `PRODUCTION`) as oversized poker cards with suit glyphs, dotted dividers, and upside-down mirrored bottom titles.
