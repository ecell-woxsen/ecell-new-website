# Reference Site DNA & Teardowns

This reference distills the design systems, typography, color palettes, and engineering patterns of the four benchmark sites.

---

## 1. Lusion (`lusion.co`) — Kinetic WebGL Sculpture

- **Core Philosophy:** The browser behaves like a real-time 3D game engine rather than a static document viewer. Scroll acts as a continuous cinematic camera playhead.
- **Typography:**
  - **Display/Body:** `Aeonik` (humanist geometric sans) at dramatic display scales (up to ~144px desktop hero statements), sentence-case, short 2–6 word conceptual phrases.
  - **Mono/Chrome:** `LusionMono` / `IBM Plex Mono` for system readouts, coordinates, and navigation metadata.
- **Color Tokens:**
  - Canvases: Deep Black (`#000000`) and Cool Off-White (`#F0F1FA` / `#FFFFFF`).
  - Chromatic Accents: Electric Blue (`#1A2FFB`), Creative Lime (`#C1FF00`), Magenta/Purple (`#8832F7`), System Red (`#FF4C41`).
- **3D & Shader Architecture:**
  - **Three.js + Custom GLSL:** Heavy reliance on `ShaderMaterial` — vertex shaders for organic wave/cloth/fluid displacement; fragment shaders for Fresnel edge glow, reflections, and chromatic aberration.
  - **Baked Simulation Data:** Complex Houdini simulations (cloth, particle morphs) are baked into compact vertex/texture data rather than brute-forced on the CPU at runtime.
  - **Zero-GC & Reflow-Free Sync:** Object pools prevent frame-drop stutters from JavaScript garbage collection; DOM cards sync to WebGL screen-space quads via cached measurements + scroll delta rather than per-frame `getBoundingClientRect()`.
  - **Post-Processing:** Bloom, subtle film grain, lens distortion, and color grading unify the 3D scene and DOM overlays.

---

## 2. Teenage Engineering (`teenage.engineering`) — Hardware Spec-Sheet Minimalism

- **Core Philosophy:** Digital product pages mirror the physical ergonomics of modular synthesizers and CAD blueprints: austere, flat, tactile, and relentlessly functional.
- **Typography:**
  - **Fonts:** Custom ultra-clean geometric/technical sans & mono (`te-20`, `te-40`). Strong open-source stand-ins: `Figtree`, `Inter` (weights `100`–`300`), `SF Mono`, or `Fira Code`.
  - **Weight & Case Discipline:** Virtually zero bold weights — hierarchy relies on **scale, tracking, and whitespace** using ultra-light/light weights (`100`–`300`). Strict **lowercase** styling for navigation, product names, and body copy; uppercase is reserved for urgent live status alerts (e.g., `"NOW OPEN!"`).
  - **Compact Scale:** Crisp restrained sizing (`~26px` headline, `19px` section titles, `16px` body, `9–12px` micro labels).
- **Color Tokens:**
  - Primary Canvas: Pure Black (`#000000`).
  - Structural Grid Borders: Dark Charcoal (`#272727`).
  - Primary Ink / Line Drawings: Mist Off-White (`#F1F2F2`) and Pure White (`#FFFFFF`).
  - Secondary Ink: Muted Gray (`#B2B2B2` / `#D1D3D4`).
  - Signal Accent: Industrial Orange (`#FF6600` / `#F05A24`) or Signal Red (`#FB3A32`), used strictly for active hardware-knob states, CTAs, and status markers.
- **Grid & UI Moves:**
  - Exposed `1px solid #272727` matrix borders forming modular spec-sheet cells.
  - Single-stroke technical line icons and wireframe drawings matching `#F1F2F2`.
  - **Zero drop shadows, zero blur-glass cards, zero decorative gradients.**

---

## 3. Active Theory v6 (`activetheory.net`) — Proprietary WebGL2 Spatial Engine

- **Core Philosophy:** A spatial, atmospheric dark-studio environment showcasing real-time rendering efficiency, conversational/spatial navigation, and strict performance budgets despite heavy graphics.
- **Engine & Performance Engineering:**
  - **Custom WebGL2 Pipeline (`Hydra`):** Functional, state-based rendering architecture with visual scene configuration stored in JSON bundles.
  - **Fast First Paint:** Aggressive code-splitting and deferred asset hydration via `requestIdleCallback` keep initial LCP fast (~1.3s desktop) before streaming heavy scenes.
  - **Off-Main-Thread Decoding & Compression:** Draco mesh compression and KTX2/Basis GPU textures decoded in Web Workers to prevent main-thread hitching.
  - **GPU Tiering & Accessibility:** Explicit capability checks (`GPU.lt(n)`) scale down particle counts and post-processing passes on weaker devices; `prefers-reduced-motion` pins animated loops to calm static states.
- **Typography & Shaders:**
  - **MSDF Typography:** Multi-channel Signed Distance Field rendering keeps vector/display type razor-sharp at arbitrary 3D camera angles and zoom levels while allowing text to participate in depth-of-field, bloom, and aberration passes.
- **Lighting & FXLayer:**
  - Near-black ambient space (`#050505`) lit by high-contrast neon/luminous accents (cyan, acid green, UV purple) unified through **FXLayer** compositing: `UnrealBloom`, ACES tone mapping, volumetric light shafts, and vignette.

---

## 4. Anduril (`anduril.com`) — Mission-Critical Defense & Lattice HUD

- **Core Philosophy:** Translates autonomous defense hardware and command-and-control software (*Lattice OS*) into an authoritative, high-contrast consumer-tech dark interface free of corporate bloat.
- **Typography:**
  - **Primary Face:** `Helvetica Now Display` / `Helvetica Now` (tightly tracked uppercase or clean sentence-case monolithic headers, ultra-legible mid-weight technical copy). Open-source stand-ins: `Inter` / `Neue Haas Grotesk` equivalents.
  - **Telemetry Layer:** Monospaced or small-caps utility labels (`01 // AUTONOMOUS`, coordinates, operational parameters) echoing military HUDs.
- **Color Tokens:**
  - Canvas: OLED Black (`#000000` / `#010101`).
  - Ink: Stark White (`#FFFFFF`) for primary headers/data; Warm Off-White (`#F1F0EA`) and Industrial Titanium Gray (`#6C6E6B`) for secondary specs and structural lines.
  - **Achromatic Discipline:** Avoids cliché "hacker neon" glows; relies on stark monochrome contrast with surgical status accents only where operationally meaningful.
- **Layout & WebGL Integration:**
  - **Common Operational Picture (COP) Cards:** Bento-grid and modular cards framed by `1px` borders, subtle tonal surface steps (`#0A0A0A`, `#121212`), coordinate numbering, and radar/status indicators.
  - **Hardware Inspection 3D:** Clean metallic low-to-mid-poly 3D models paired with wireframe diagnostics, exploded/disassembly scroll sequences, and interactive telemetry hotspots.
  - **Mechanical Motion:** Fast, purposeful transitions (`cubic-bezier(0.16, 1, 0.3, 1)`), sweeping scanlines/borders, and rapid state switches that feel like real-time software rather than marketing fluff.
