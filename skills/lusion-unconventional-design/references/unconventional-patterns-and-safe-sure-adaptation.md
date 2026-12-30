# Unconventional UI Patterns & Safe & Sure Adaptation Recipes

Production CSS (Tailwind CSS v4 + `brand/tokens/tokens.css`) and React/GSAP patterns translating Lusion's spatial design language into **Safe & Sure Projects (*The Invisible Plant*)** while strictly obeying `relavent_information/CLAUDE.md` and `docs/04-design-system.md`.

---

## 1. Side-by-Side Translation Matrix

| Pattern | Lusion Raw Implementation | Safe & Sure Adaptation (`tokens.css` + `CLAUDE.md`) |
|---|---|---|
| **Header Shell** | Transparent fixed overlay, corner pills, `mix-blend-mode: exclusion` logo | Same transparent fixed overlay (`--z-nav`), SVG mark top-left (handed off via GSAP `Flip` from `S00`), minimal Menu + single CTA top-right, auto-hides on scroll down, restores on scroll up |
| **Menu Drawer** | 3 floating `310px` tilted cards over right-side dark scrim | 3 stacked `--ss-forest-900` / `--ss-abyss` panels framed by `1px solid var(--ss-line-strong)` (`--radius-1` / `--radius-2`), staggered tilt settle with `--ease-out-expo`, directional `--ss-void` scrim |
| **Primary CTA** | Dot-to-arrow cobalt flood (`• OUR APPROACH` → `#1a2ffb`) | `--ss-forest-800` surface + `1px solid var(--ss-line-strong)` frame + `--ss-signal` (`#4DFF9A`) DrawSVG current traveling the perimeter (`400ms`), or mirror dot-to-arrow morph using `--ss-signal` accent |
| **Display Headlines** | `10vw` `Aeonik` `-0.02em` tracking, negative left optical hang, 3D spline behind | `--step-display-xl`/`xxl` `--font-display` (`Cindie 2` / `Michroma`), `--leading-display` (`0.92`), optical hang `-0.03em`, `Energise` sweep reveal, WebGL route/spline passing behind calm frame zones |
| **Registration Marks** | Typed `+` characters in 4/5-column rows, `[[ 001 ]]` mono brackets | **Drawn SVG** `+` / `┌ ┐` hairline marks (`stroke: var(--ss-line-strong)`, `1.25px`) — zero typed ASCII brackets or mono micro-labels |
| **Brand Credentials** | 3 infinite opposing logo marquee rows | **No marquees (banned):** Calm static monochrome white grid (`Siemens`, `Schneider`, `Mettler Toledo`) |
| **Scroll Continuity** | Footer `NEXT PAGE` scroll-fill auto-routes to `/about` | `S04 → S05` oval aperture expansion (scrubbed into live telemetric stage) + route transition continuity without hard cuts |

---

## 2. Corner-Pinned Transparent HUD Shell (CSS + React Structure)

```css
/* Matches Lusion's zero-bar floating HUD, themed strictly to Safe & Sure tokens */
.ss-hud {
  position: fixed;
  inset: 0 0 auto 0;
  z-index: var(--z-nav);
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: clamp(1.25rem, 3vw, 2.5rem) var(--margin-page);
  pointer-events: none;
  transition: transform var(--dur-base) var(--ease-out-expo), opacity var(--dur-fast) ease;
}

.ss-hud[data-hidden="true"] {
  transform: translate3d(0, -120%, 0);
  opacity: 0;
}

.ss-hud__slot {
  pointer-events: auto;
  display: inline-flex;
  align-items: center;
  gap: var(--space-3);
}
```

---

## 3. Floating 3-Card Bento Menu Drawer (Tilted Staggered Reveal)

Adopts Lusion's 3-panel top-right bento architecture instead of a generic full-screen overlay, restyled to Safe & Sure's `--ss-forest-900` surface, `1px` `--ss-line-strong` hairlines, and `Inter` typography (no monospace).

```css
.ss-menu-scrim {
  position: fixed;
  inset: 0;
  z-index: calc(var(--z-nav) - 1);
  background: linear-gradient(270deg, rgba(3, 8, 6, 0.82) 0%, rgba(3, 8, 6, 0.15) 65%, rgba(3, 8, 6, 0) 100%);
  opacity: 0;
  pointer-events: none;
  transition: opacity var(--dur-base) var(--ease-out-expo);
}

.ss-menu-scrim[data-open="true"] {
  opacity: 1;
  pointer-events: auto;
}

.ss-menu-stack {
  position: fixed;
  top: clamp(4.75rem, 8vh, 6rem);
  right: var(--margin-page);
  z-index: var(--z-nav);
  width: min(21rem, calc(100vw - 2 * var(--margin-page)));
  display: flex;
  flex-direction: column;
  gap: var(--space-3);
  pointer-events: none;
}

.ss-menu-card {
  background: var(--ss-forest-900);
  border: var(--hairline) solid var(--ss-line-strong);
  border-radius: var(--radius-2);
  padding: var(--space-5);
  color: var(--ss-white);
  opacity: 0;
  transform: translate3d(0, 6.5rem, 0) rotate(-3.5deg);
  transition:
    transform 520ms var(--ease-out-expo) var(--stagger-delay, 0ms),
    opacity 380ms var(--ease-out-expo) var(--stagger-delay, 0ms);
}

.ss-menu-stack[data-open="true"] .ss-menu-card {
  opacity: 1;
  transform: translate3d(0, 0, 0) rotate(0deg);
  pointer-events: auto;
}
```

### Dual-Layer Slot-Roll Menu Link (Clean `Inter` + Tabular Index)

```css
.ss-slot-link {
  position: relative;
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  padding-block: var(--space-2);
  font-family: var(--font-sans);
  font-size: var(--step-lead);
  letter-spacing: var(--tracking-tight);
  color: var(--ss-white-80);
  overflow: hidden;
}

.ss-slot-link__track {
  position: relative;
  display: inline-block;
  overflow: hidden;
  line-height: 1.25;
}

.ss-slot-link__primary,
.ss-slot-link__clone {
  display: block;
  transition: transform var(--dur-fast) var(--ease-signal);
}

.ss-slot-link__clone {
  position: absolute;
  inset: 100% 0 auto 0;
  color: var(--ss-signal);
}

.ss-slot-link:hover .ss-slot-link__primary,
.ss-slot-link:focus-visible .ss-slot-link__primary {
  transform: translate3d(0, -100%, 0);
}

.ss-slot-link:hover .ss-slot-link__clone,
.ss-slot-link:focus-visible .ss-slot-link__clone {
  transform: translate3d(0, -100%, 0);
}
```

---

## 4. Tactile Morphing CTA & Charged Hairline Button

Combines Lusion's mirror-symmetric dot-to-arrow morph with Safe & Sure's `--ss-signal` hairline perimeter charge.

```css
.ss-cta-pill {
  position: relative;
  display: inline-flex;
  align-items: center;
  gap: 0.75rem;
  padding: 0.85rem 1.35rem;
  border-radius: var(--radius-1);
  background: var(--ss-forest-800);
  border: var(--hairline) solid var(--ss-line-strong);
  color: var(--ss-white);
  font-family: var(--font-sans);
  font-size: var(--step-small);
  font-weight: 500;
  letter-spacing: var(--tracking-caps);
  text-transform: uppercase;
  overflow: hidden;
  transition:
    background-color var(--dur-fast) var(--ease-signal),
    border-color var(--dur-fast) var(--ease-signal),
    color var(--dur-fast) var(--ease-signal);
}

.ss-cta-pill__dot {
  width: 6px;
  height: 6px;
  border-radius: 999px;
  background: var(--ss-signal);
  transition: transform var(--dur-fast) var(--ease-out-expo), opacity var(--dur-fast);
}

.ss-cta-pill__arrow {
  position: absolute;
  right: 1.15rem;
  opacity: 0;
  transform: translate3d(-0.6rem, 0, 0);
  transition: transform var(--dur-fast) var(--ease-out-expo), opacity var(--dur-fast);
}

.ss-cta-pill__label {
  transition: transform var(--dur-fast) var(--ease-out-expo);
}

.ss-cta-pill:hover,
.ss-cta-pill:focus-visible {
  background: var(--ss-signal);
  border-color: var(--ss-signal);
  color: var(--ss-void);
}

.ss-cta-pill:hover .ss-cta-pill__dot,
.ss-cta-pill:focus-visible .ss-cta-pill__dot {
  transform: scale(0);
  opacity: 0;
}

.ss-cta-pill:hover .ss-cta-pill__label,
.ss-cta-pill:focus-visible .ss-cta-pill__label {
  transform: translate3d(-0.65rem, 0, 0);
}

.ss-cta-pill:hover .ss-cta-pill__arrow,
.ss-cta-pill:focus-visible .ss-cta-pill__arrow {
  opacity: 1;
  transform: translate3d(0, 0, 0);
}
```

---

## 5. Optical-Hang Monumental Headline Over 3D Depth

```css
.ss-editorial-stage {
  position: relative;
  display: grid;
  grid-template-columns: repeat(12, minmax(0, 1fr));
  column-gap: var(--gutter);
  padding: var(--space-section) var(--margin-page);
}

.ss-display-hang {
  grid-column: 1 / span 10;
  font-family: var(--font-display);
  font-size: var(--step-display-xl);
  line-height: var(--leading-display);
  letter-spacing: var(--tracking-display);
  text-transform: uppercase;
  color: var(--ss-white);
  margin-left: -0.04em; /* Optical left-edge alignment matching Lusion */
  max-width: 14ch;
}

/* Contrast protection when bright WebGL pulses pass behind headline */
.ss-display-scrim {
  background: radial-gradient(
    ellipse 70% 60% at 30% 45%,
    rgba(6, 18, 12, 0.72) 0%,
    rgba(6, 18, 12, 0) 100%
  );
}

@media (max-width: 1024px) {
  .ss-editorial-stage { grid-template-columns: repeat(6, minmax(0, 1fr)); }
  .ss-display-hang { grid-column: 1 / -1; }
}

@media (max-width: 640px) {
  .ss-editorial-stage { grid-template-columns: repeat(4, minmax(0, 1fr)); }
}
```

---

## 6. Drawn Registration Marks (SVG, Never Typed Text)

```tsx
export function RegistrationRow({ count = 4 }: { count?: number }) {
  return (
    <div
      aria-hidden="true"
      className="col-span-full flex items-center justify-between py-4"
    >
      {Array.from({ length: count }).map((_, idx) => (
        <svg
          key={idx}
          width="14"
          height="14"
          viewBox="0 0 14 14"
          fill="none"
          className="text-[var(--ss-line-strong)]"
        >
          <path
            d="M7 1V13M1 7H13"
            stroke="currentColor"
            strokeWidth="1.25"
            strokeLinecap="round"
          />
        </svg>
      ))}
    </div>
  );
}
```

---

## 7. Do / Don't Compliance Checklist (`CLAUDE.md` Contract)

- **DO** use Lusion's spatial freedom: single transparent HUD, tilted bento menu stack, optical-hang monumental display type, WebGL splines/routes passing behind calm grid zones, and seamless continuity handoffs (preloader → corner mark, index aperture → telemetric stage).
- **DO** enforce `font-feature-settings: "tnum"` on every live telemetry value and stat in `Inter`.
- **DO NOT** copy Lusion's `IBMPlexMono` / `LusionMono` small labels — all sub-display text in this project uses `Inter`.
- **DO NOT** implement Lusion's 3-row infinite logo marquee or any horizontal scrolling text.
- **DO NOT** copy Lusion's 4× glyph-duplicated hover wave if it reads like random character scrambling; stick to `Energise`, `Lock-in`, `Acquire`, `Trace`, and `Index charge`.
- **DO NOT** use decorative em-dashes (`—`) in UI copy; use spacing, scale, and layout instead.
