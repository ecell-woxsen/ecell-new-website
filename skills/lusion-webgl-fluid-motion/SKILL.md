---
name: lusion-webgl-fluid-motion
description: >-
  Use this skill when implementing Lusion-inspired real-time WebGL fluid motion,
  GPGPU ping-pong velocity or Navier-Stokes advection shaders, 2.5D depth-map
  hover parallax, scroll-velocity 3D cloth/plane warps, pointer-reactive
  magnetic 3D physics clusters, curl-noise instanced particle clouds,
  velocity-coupled chromatic aberration with blue-noise dithering, or
  reflow-free DOM-to-WebGL synchronization in Next.js, React Three Fiber, GSAP,
  and Lenis.
---

# Lusion WebGL Fluid Motion & Shader Pipeline

Engineer Lusion-grade real-time WebGL fluid motion, scroll-driven 3D choreography, and tactile shader effects in Next.js + React Three Fiber + Lenis + GSAP.

## Reality Check: How Live `lusion.co` Achieves Fluid Motion

Live inspection of `https://lusion.co` (Three.js r158, single fixed `#canvas` over a virtual-scroll DOM) reveals an important architectural distinction: **there is no noisy global neon Navier-Stokes smoke trail drawn over light editorial sections.** Instead, fluid organic responsiveness is split across purpose-built, scene-specific simulations:

1. **Pointer-Reactive Rigid-Body Physics Cluster (Hero):** Cursor movement applies repulsion/attraction and rotational impulse to instanced/clustered 3D bodies (`cross.buf`) shaded with HDR matcaps (`matcap.exr`).
2. **Scroll-Velocity 3D Curved Cloth Warp (Showreel):** A DOM-synced WebGL video plane bends along top/bottom/side edges via vertex displacement proportional to scroll progress and velocity while crossfading from duotone to full color.
3. **2.5D Depth-Map Hover Parallax (Project Cards):** Every project card pairs `home.webp` + `home_depth.webp` on a WebGL plane synced to the DOM grid, shifting UV depth smoothly on pointer hover.
4. **Volumetric Curl-Noise Instanced Particle Clouds (About / Crater):** Thousands of instanced spheres swirl via curl-noise fields with depth-of-field bokeh glints.
5. **Velocity-Coupled Chromatic Dispersion & Hyper-Bloom (3D Tunnel):** Full-screen post-processing triggers a radial rainbow dispersion ring, horizontal scanline striations, and bloom driven by scroll speed.

When a fluid wake or current distortion is needed (for example, pointer-reactive energy wakes in *The Invisible Plant*), pair these scene-specific techniques with an optional **quarter-res ping-pong velocity buffer** or **2D Navier-Stokes GPGPU solver**.

## 6-Step Implementation Workflow

### Step 1: Mount One Persistent Canvas + Reflow-Free DOM Sync
- Keep **one** fixed `<Canvas>` (`position: fixed; inset: 0; z-index: 0; pointer-events: none` or routed pointer events) across all routes so WebGL contexts and textures survive navigation without flicker.
- Never call `getBoundingClientRect()` inside `requestAnimationFrame` or `useFrame`. Measure DOM element rects via `ResizeObserver` / resize events, store document-relative coordinates, and subtract Lenis smoothed `scrollY` mathematically inside `useFrame`.

### Step 2: Select the Fluid / Motion Primitive Per Section
Choose the lightest GPU primitive that delivers the physical behavior:
- **Velocity Buffer Trail (Lightest):** 2× quarter-res `HalfFloatType` ping-pong targets splatting pointer delta + self-advecting with exponential decay (`0.90–0.94`) to warp UVs or energy grids.
- **Full 2D Navier-Stokes FBO (True Fluid):** Splat → Curl → Vorticity Confinement → Advection → Divergence → Jacobi Pressure (16–24 passes High tier / 8 passes Mid tier) → Gradient Subtraction, used as a refraction/normal field rather than raw neon dye.
- **2.5D Depth-Map Cards:** Color + grayscale depth map UV offset driven by damped pointer coordinates.
- **Scroll-Curved Cloth Plane:** Subdivided `PlaneGeometry` (`24×24`+) deformed in the vertex shader by smoothed scroll velocity.
- **Pointer-Reactive Instanced Cluster:** `InstancedMesh` with pre-allocated math scratchpads (`Object3D`, `Vector3`) and exponential `damp()` settling.
- **Curl-Noise Particle Field:** Analytic 3D curl noise in vertex shader driving instanced spheres or point sprites.

### Step 3: Optimize Geometry, Textures & Baked Animations
Map Lusion's custom `.buf` + baked animation + packed `_arm.webp` + `matcap.exr` workflow directly to Next.js/R3F tooling:
- Compress GLB geometry with `gltf-transform` (**Meshopt** or **Draco**) and encode textures as **KTX2** (BasisU).
- Pack AO / Roughness / Metallic into RGB channels of a single texture (ARM convention) to cut texture lookups.
- Bake complex cloth, fracture, or particle morphs offline (Blender / Houdini) into Vertex Animation Textures (VAT) or compact transform curves instead of running heavy CPU solvers per frame.

### Step 4: Unify the Scene With a Shared Post-Processing Stack
- **Selective Bloom:** Set `luminanceThreshold > 1.0` so only deliberate high-intensity signal emissions bloom; never bloom base surfaces or UI.
- **Velocity-Coupled Chromatic Aberration:** Gate radial RGB offset to fast scroll velocity or camera dives (`offset ≈ 0` at rest).
- **Blue-Noise / Interleaved Gradient Dithering:** Always apply subtle 1/255 dithering in the final fragment pass to abolish 8-bit color banding on dark green-black or obsidian gradients.
- **Tone Mapping:** Use ACES Filmic or AgX consistently across 3D and CSS/video color grading.

### Step 5: Enforce Zero-GC `useFrame` & Tier Scaling
- Pre-allocate `THREE.Vector2`, `THREE.Vector3`, `THREE.Matrix4`, `THREE.Quaternion`, and `THREE.Object3D` at module scope or in `useMemo`—never allocate inside `useFrame`.
- Clamp DPR by hardware tier (`High <= 2`, `Mid <= 1.5`, `Low = 1`) and pause off-screen section scenes.
- Under `prefers-reduced-motion: reduce` or `Low` tier, bypass GPGPU ping-pong loops and render crisp stills or pre-baked `.webm`/`.mp4` loops (`byts`).

### Step 6: Map to Safe & Sure Projects (*The Invisible Plant*)
When implementing in this repository, obey `relavent_information/CLAUDE.md` and `docs/06-visual-system-3d.md`:
- **Light is information:** Only energy routes, PLC scan sweeps, VFD sine/PWM harmonics, fault sparks, and active probe wakes emit `--ss-signal` (`#4DFF9A`) or peak `--ss-spark` (`#C6FF4D`) on `--ss-abyss` (`#06120C`) / `--ss-forest-*`.
- **Section Mapping:**
  - `S01` Hero & `S05` Telemetric Dive: Pointer velocity-buffer energy wake over the wireframe sky field + flow-line current pulses + velocity-gated chromatic edge split during the rung 1 → rung 6 camera dive.
  - `S03` Capabilities: Real-time shader worlds for *The Drive* (PWM-to-sine + rotating stator field) and *The Balance* (capacitor-stage harmonic cleanup) + damped pointer interaction.
  - `S06` Project Byts: 2.5D depth-map hover parallax (`home` + `depth`) paired with a cursor-masked or diagonal-wipe X-ray schematic reveal.
  - `S07` Closing Visual: Curl-noise field coil / plucked three-phase sine wave / territory site pulse cloud with blue-noise dithered dark-green atmosphere.
- **Bans:** Zero toy-like rainbow/cobalt washes (`#1a2ffb`, `#ff4c41`, `#8832f7`), zero bouncy springs, and zero harsh glass-shatter or UI click SFX (sound stays off by default).

## Detailed References

Read these on demand before writing shaders or WebGL components:
- [Live Site WebGL & Pipeline Teardown](./references/live-site-webgl-teardown.md) — Verified findings from `https://lusion.co` (`.buf` assets, `matcap.exr`, `home_depth.webp`, tunnel stages, SMAA, blue noise, virtual scroll).
- [Fluid Simulation, Shader & R3F Recipes](./references/fluid-and-shader-recipes.md) — Production GLSL + R3F TypeScript implementations (velocity buffer, Navier-Stokes FBO, 2.5D depth parallax + X-ray, scroll-bent cloth plane, magnetic `InstancedMesh`, curl noise, blue-noise dither, reflow-free rect sync).

## Verification Checklist

- [ ] **Single WebGL Context:** Confirm only one WebGL `<canvas>` mounts across all routes.
- [ ] **Zero-GC & Reflow-Free:** No `new THREE.*` allocations and zero `getBoundingClientRect()` calls inside `useFrame` or RAF callbacks.
- [ ] **HalfFloat & Fallback Safety:** Verify `HalfFloatType` ping-pong targets degrade cleanly or fall back when unsupported, and DPR is clamped (`<= 2`).
- [ ] **Reduced Motion & Tiering:** Confirm `prefers-reduced-motion: reduce` disables continuous scroll-scrubbed warps and high-frequency FBO loops.
- [ ] **Build & Typecheck:** Run `bun run build` (or `npx tsc --noEmit` + lint) in the target Next.js app with zero WebGL/shader compilation warnings in the browser console.
