# Design Tokens & Component Primitives

Ready-to-adapt CSS custom properties and structural UI primitives inspired by Teenage Engineering, Anduril, Lusion, and Active Theory.

---

## 1. Core CSS Token System

Pick **one** primary signal accent per project (e.g., `#FF6600` for Teenage Engineering hardware orange, `#1A2FFB` / `#C1FF00` for Lusion kinetic energy, or a domain-specific tactical signal color).

```css
:root {
  /* Surface Hierarchy (OLED Dark Baseline) */
  --bg-canvas: #000000;
  --bg-elevated: #09090b;
  --bg-panel: #111113;
  --bg-panel-hover: #18181b;

  /* Structural Hairlines (No Drop Shadows) */
  --border-hairline: #272727;
  --border-active: #525252;

  /* Ink Ramp */
  --ink-primary: #f1f2f2;
  --ink-bright: #ffffff;
  --ink-secondary: #b2b2b2;
  --ink-telemetry: #6c6e6b;

  /* Single Surgical Signal Accent (Override per brand) */
  --accent-signal: #ff6600;
  --accent-signal-muted: rgba(255, 102, 0, 0.14);

  /* Typography */
  --font-display: 'Inter', 'Helvetica Neue', Arial, sans-serif;
  --font-mono: 'IBM Plex Mono', 'SF Mono', 'Fira Code', monospace;

  /* Mechanical Motion */
  --ease-mechanical: cubic-bezier(0.16, 1, 0.3, 1);
  --ease-snap: cubic-bezier(0.22, 1, 0.36, 1);
}
```

---

## 2. Exposed `1px` Matrix Grid (Teenage Engineering + Anduril COP)

Instead of floating cards with `box-shadow` and `gap: 24px`, collapse borders into an engineered schematic grid using a `1px` background gap trick:

```css
.matrix-grid {
  display: grid;
  grid-template-columns: repeat(12, minmax(0, 1fr));
  gap: 1px;
  background-color: var(--border-hairline);
  border: 1px solid var(--border-hairline);
}

.matrix-cell {
  background-color: var(--bg-canvas);
  padding: 1.5rem;
  transition: background-color 200ms var(--ease-snap);
}

.matrix-cell:hover {
  background-color: var(--bg-elevated);
}
```

---

## 3. HUD Telemetry Header & Crosshair Brackets

Frame key sections or hardware viewports with coordinate-style indices and subtle corner ticks (`┌ ┐ └ ┘`) rather than heavy borders or rounded badges:

```tsx
export function TelemetryLabel({
  index,
  label,
  status,
}: {
  index: string;
  label: string;
  status?: string;
}) {
  return (
    <div className="flex items-center justify-between border-b border-[#272727] pb-2 font-mono text-[11px] uppercase tracking-[0.14em] text-[#6c6e6b]">
      <span>
        <span className="text-[#f1f2f2]">{index}</span> // {label}
      </span>
      {status && (
        <span className="flex items-center gap-2 text-[#f1f2f2]">
          <span className="inline-block h-1.5 w-1.5 bg-[var(--accent-signal)]" />
          {status}
        </span>
      )}
    </div>
  );
}
```

---

## 4. Tactile Inverted CTA Button (Zero Shadows)

Buttons switch polarity instantaneously or with a crisp horizontal wipe—never soft-fade glows:

```css
.btn-tactical {
  position: relative;
  display: inline-flex;
  align-items: center;
  gap: 0.75rem;
  padding: 0.75rem 1.25rem;
  border: 1px solid var(--border-active);
  background: transparent;
  color: var(--ink-bright);
  font-family: var(--font-mono);
  font-size: 0.75rem;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  transition:
    background-color 180ms var(--ease-snap),
    color 180ms var(--ease-snap),
    border-color 180ms var(--ease-snap);
}

.btn-tactical:hover {
  background-color: var(--ink-bright);
  border-color: var(--ink-bright);
  color: var(--bg-canvas);
}

.btn-tactical-accent:hover {
  background-color: var(--accent-signal);
  border-color: var(--accent-signal);
  color: var(--bg-canvas);
}
```

---

## 5. Typography Rules Checklist

- **Monolithic Hero Headlines:** `clamp(2.5rem, 6vw, 6.5rem)`, line-height `0.95`–`1.05`, letter-spacing `-0.035em`.
- **Hardware Spec Mode (TE-inspired):** Use lighter display weights (`300` or `400`), rely on scale jumps and generous negative space rather than `font-weight: 700+`.
- **Technical Body Copy:** `1rem` (`16px`) to `1.125rem` (`18px`), line-height `1.5`, max line measure `60ch`, color `#B2B2B2` or `#F1F2F2` against `#000000`.
- **Tabular Numerals:** Always apply `font-variant-numeric: tabular-nums` to counters, coordinates, specs, and live telemetry metrics so changing digits never jitter horizontally.
