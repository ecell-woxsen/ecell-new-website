---
name: kinetic-industrial-web
description: >-
  Architects and builds high-craft, WebGL-infused, industrial-minimalist websites
  inspired by Lusion, Teenage Engineering, Active Theory v6, and Anduril. Use
  when designing or implementing flagship marketing sites, 3D product showcases,
  tactical dark-UI dashboards, scroll-choreographed storytelling pages, or
  Next.js/React WebGL experiences that require precision grids, custom shaders,
  monospaced telemetry, and 60fps performance discipline.
---

# Kinetic Industrial Web Architecture

Build websites that fuse **engineered industrial restraint** (Teenage Engineering, Anduril) with **tactile real-time WebGL and scroll-driven choreography** (Lusion, Active Theory v6).

## The Four-Pillar Synthesis

Every design and engineering decision should balance these four complementary traits:

1. **Lusion — Scroll-as-Playhead & Tactile WebGL**
   - Treat the viewport as a real-time 3D stage behind a crisp DOM layer.
   - Drive camera pathing, geometry morphs, and shader uniforms continuously from smooth scroll progress and pointer raycasts.
   - Synchronize DOM bounds to WebGL quads without `getBoundingClientRect()` layout thrashing inside `requestAnimationFrame`.
2. **Teenage Engineering — Hardware Spec-Sheet Minimalism**
   - Eliminate drop shadows, glassmorphism bloat, and decorative gradients.
   - Use **explicit `1px` hairline matrix borders** (`#272727`), strict coordinate alignment, and stark monochrome surfaces (`#000000` canvas, `#F1F2F2` ink) with a single surgical signal accent (e.g., industrial orange `#FF6600` or safety green/red).
   - Rely on weight contrast (ultra-light to regular grotesk + crisp monospace), tight tracking, and deliberate casing instead of heavy bold headings.
3. **Active Theory v6 — GPU-Tiered Spatial Polish & MSDF Discipline**
   - Unify 3D renders and UI chrome through cohesive color grading, subtle grain, and controlled bloom rather than slapping flat cards over 3D scenes.
   - Lazy-load heavy geometry/textures (Draco, KTX2/Basis, `requestIdleCallback`), detect GPU capability tiers, and degrade gracefully for low-power devices and `prefers-reduced-motion`.
4. **Anduril — Tactical Authority & Lattice HUD Telemetry**
   - Frame hardware and engineering capabilities like a live command-and-control system: coordinate tags, system status indicators, thin-lined telemetry cards, and interactive 3D/wireframe inspection.
   - Use **mechanical, high-precision motion** (snappy cubic-bezier deceleration, zero playful bounce) and authoritative neo-grotesk + monospace pairings.

For detailed per-site breakdowns, CSS tokens, and WebGL patterns, read the reference files on demand:
- [Site DNA & Reference Teardowns](./references/site-dna.md)
- [WebGL, Shader & Motion Patterns](./references/webgl-and-motion-patterns.md)
- [Design Tokens & Component Primitives](./references/design-tokens-and-components.md)

## Workflow

### Step 1: Lock the Aesthetic & Technical Mode

Before writing components, select the target blend based on the brand/domain:
- **Industrial / Defense / Hardware Engineering** (e.g., industrial automation, robotics, energy, aerospace): Lead with **Anduril + Teenage Engineering** (monochrome OLED dark canvas, `1px` structural grids, neo-grotesk headlines, monospace telemetry readouts, restrained signal accent) and layer **Lusion / Active Theory** WebGL depth (shader background field, interactive 3D schematic/hardware viewport, smooth scroll choreography).
- **Creative Studio / Product Launch**: Lead with **Lusion + Active Theory** (full-bleed WebGL hero, scroll-driven camera transitions, custom post-processing, DOM-synced media planes) anchored by **Teenage Engineering** typographic micro-chrome.

### Step 2: Establish the Design System First

1. Define CSS custom properties for surface hierarchy (`#000000` / `#050505` canvas, `#0D0D0D` elevated panel, `#272727` hairline border), ink ramp (`#F1F2F2` primary, `#B2B2B2` muted, `#6C6E6B` telemetry), and **one** primary signal accent.
2. Configure a two-font pairing in Next.js (`next/font`) or CSS:
   - **Display/UI Sans:** Neo-grotesk (`Inter`, `Helvetica Neue` / `Helvetica Now` style, or `Space Grotesk` / `Figtree` when geometric hardware minimalism is desired) with tight headline tracking (`-0.03em` to `-0.04em`).
   - **Telemetry Mono:** `IBM Plex Mono`, `JetBrains Mono`, or `SF Mono` for indices (`01 //`), coordinates, specs, live status pills, and technical metadata.
3. Enforce **zero drop shadows** and **zero arbitrary rounded-bubble cards** (`border-radius: 0px` or sharp `2px` chamfered corners) unless explicitly justified. Depth comes from tonal contrast, `1px` borders, and WebGL z-depth.

### Step 3: Build the Layered Canvas + DOM Architecture

In React / Next.js App Router:
1. Mount a **single persistent WebGL `<canvas>`** (`position: fixed; inset: 0; pointer-events: none; z-index: 0`) in a client boundary wrapper so page/section transitions remain fluid without re-initializing WebGL contexts.
2. Keep semantic HTML/DOM content in a clean foreground layer (`position: relative; z-index: 10`) for full accessibility, SEO, keyboard navigation, and crisp native text rendering.
3. Implement **DOM-to-WebGL sync** by caching layout positions on `resize` and combining them with the virtual/smooth scroll offset inside `requestAnimationFrame` — never call `getBoundingClientRect()` every frame.
4. Enforce **zero-GC render loops**: pre-allocate `Vector2`, `Vector3`, `Matrix4`, and uniform objects outside `requestAnimationFrame`.

### Step 4: Choreograph Motion & Micro-Interactions

1. Use **Lenis** (or a single unified RAF scroll dampener) so scroll input acts as a smooth timeline playhead (`scrollProgress` in `[0, 1]`).
2. Apply **mechanical easing curves** (`cubic-bezier(0.16, 1, 0.3, 1)` or `cubic-bezier(0.22, 1, 0.36, 1)`) for UI reveals, hairline border draws, and scramble/split-text transitions. Avoid elastic/bouncy springs.
3. Add **tactile micro-feedback** sparingly:
   - Hairline crosshair/corner brackets (`+` or `┌ ┐ └ ┘`) on active/hovered cards.
   - Monospace counter ticks or subtle character-scramble reveals on telemetry labels.
   - Optional mute-first audio feedback or subtle cursor coordinate HUD if appropriate for the brand.
4. Honor `@media (prefers-reduced-motion: reduce)` and provide a static/low-GPU fallback tier (`deviceMemory` / `hardwareConcurrency` / WebGL capability check).

### Step 5: Verify Performance, Accessibility & Visual Craft

Before finishing any build, verify:
- [ ] **No layout thrashing:** Zero per-frame `getBoundingClientRect()` or style recalculations inside RAF loops.
- [ ] **Bundle & Asset Discipline:** Dynamic import (`next/dynamic` with `ssr: false`) for Three.js/WebGL canvases so SSR HTML paints immediately (target LCP < 1.5s). Compress 3D models (Draco/meshopt) and textures (WebP/AVIF/KTX2).
- [ ] **Contrast & Readability:** Text over WebGL scenes has sufficient luminance separation (scrims, vignette, or controlled shader brightness) and passes WCAG AA contrast for body copy.
- [ ] **Clean Build & Runtime Check:** Run `bun run build` / `npm run build` (and lint) and visually inspect desktop + mobile viewports, verifying smooth scroll, canvas resize behavior, and reduced-motion mode.
