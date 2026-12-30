# Live Site WebGL & Pipeline Teardown (`https://lusion.co`)

Observed directly via Chrome DevTools inspection of `https://lusion.co` at `1440×900` across Homepage (`0%` → `100%`), About (`/about`), Projects (`/projects`), and Oryzo AI Case Study (`/projects/oryzo_ai`).

---

## 1. Runtime Architecture & Scroll Engine

- **Stack:** Astro static shell + single monolithic ES module bundle (`/_astro/hoisted.*.js`) embedding **Three.js r158** (`THREE.REVISION === "158"`).
- **Routing:** Client-side History API SPA transitions (`#transition-overlay`, `z-index: 100`) keep the WebGL context and WebAudio engine alive across `/`, `/about`, `/projects`, and `/projects/<slug>`.
- **Canvas Layering:**
  - `#canvas`: Fixed full-viewport WebGL2 canvas (`position: fixed; inset: 0; width: 100%; height: 100%; overflow: hidden; overscroll-behavior: none; touch-action: none; pointer-events: auto;`). Stays `display: none` behind `#preloader` until `html.is-ready` sets `display: block`.
  - `#header-right-sound-btn > canvas`: Dedicated `44.8×44.8px` (`3.2em × 3.2em`) 2D canvas drawing the live audio waveform toggle.
- **Virtual Scroll Synchronization:**
  - Native scrolling is locked (`html, body { width: 100%; height: 100%; overflow: hidden; overscroll-behavior: none; }`).
  - A custom virtual scroll loop listens to wheel/touch/keyboard delta, smooths progress, translates `#sections-container` inside fixed `#ui` via GPU `translate3d(...)`, and synchronizes 3D cameras, splines, and DOM-matched planes 1:1 without per-frame DOM reflows.

---

## 2. Custom Binary, Texture & Audio Pipeline

Observed in Network requests during full-site traversal:

| Asset Type | Observed Files | Engineering Purpose |
|---|---|---|
| **Custom Geometry & Baked Animation (`.buf`)** | `cross.buf`, `line_reel.buf`, `line_goal.buf`, `line_capability.buf`, `astronaut_*.buf`, `grid_structure_hd.buf`, `tunnel_block_base.buf`, `tunnel_block_wall.buf`, `diamond.buf`, `broken_glass.buf` + `broken_glass_animation.buf`, `rock_0..3.buf` + `rock_animation_0..3.buf`, `terrain.buf`, `terrain_lines.buf`, `sphere_l/m/s/xs.buf`, team scans (`edan.buf`, `ffi.buf`, `pierre.buf`, `yannic.buf`, `paul.buf`, `andrii.buf`, `sunny.buf`) | Compact custom binary vertex/index/transform buffers avoiding verbose JSON/glTF overhead; complex glass shatter and floating rock trajectories are pre-baked offline into `*_animation.buf` instead of running heavy runtime physics. |
| **HDR Matcap & Packed PBR** | `matcap.exr`, `white_matcap.jpg`, `*_base.webp`, `*_nor.webp`, `*_arm.webp` | OpenEXR HDR matcap delivers crisp, zero-light-cost studio reflections on hero crosses; ARM textures pack Ambient Occlusion, Roughness, and Metallic into RGB channels of a single `.webp`. |
| **2.5D Card Depth Pairs** | `home.webp` + `home_depth.webp` per project | Enables GPU cursor-driven 2.5D parallax displacement on flat DOM-synced portfolio cards without loading 12+ heavy 3D scenes. |
| **Post-Processing LUTs & Dithering** | `smaa-search.png`, `smaa-area.png`, `LDR_RGB1_0.png`, `flip_texture.png`, `font.png` | Hardware-grade SMAA anti-aliasing lookup tables, **Blue Noise** texture (`LDR_RGB1_0.png`) to eliminate gradient banding on `#000000` scenes, and bitmap/MSDF glyph atlas (`font.png`) for 3D spatial text and data rain. |
| **WebAudio Stems & Reactive SFX** | `generic.ogg`, `cinematic_0/2/3.ogg`, `generic_end.ogg`, `hover_0/1/2.ogg`, `click_0/1.ogg`, `focus_0/1/2.ogg`, `page_0/1.ogg`, `glass_broken.ogg` | Section-adaptive ambient music loops paired with tactile micro-SFX and event-synced glass shatter audio. |

---

## 3. Scene-by-Scene WebGL & Motion Mechanics

### A. Hero Interactive Physics Cluster (`#home-hero`)
- Framed inside a rounded (`20px`) dark void viewport on `#f0f1fa` off-white.
- Cluster of hollow 6-way rounded 3D cross bodies (`cross.buf`) in matte off-white, glossy obsidian, and matte/glossy electric cobalt (`#1a2ffb`).
- Pointer velocity injects attraction/repulsion and angular impulse; bodies collide, tumble, and settle with damped inertia.
- Shaded via `matcap.exr`, producing crisp specular highlights on dark/cobalt crosses and a subtle iridescent greenish-blue rim on matte off-white crosses.

### B. 3D Spline Tubes Threading Behind DOM Typography (`#home-reel`, Portal Intro, Expertise)
- Thick 3D extruded ribbons/tubes (`line_reel.buf`, `line_goal.buf`, `line_capability.buf`) curve diagonally across the viewport **behind** giant DOM headlines (`10vw`–`12vw`).
- Scroll progress extrudes/draws or translates along the spline path, creating true foreground/background depth between HTML text and WebGL geometry.

### C. Scroll-Driven Curved Cloth Showreel Morph (`#home-reel` → `PLAY REEL`)
- Starts as a compact bottom-left video card (`desktop.mp4`) rendered in an electric-blue duotone shader.
- As the user scrolls into the showreel beat, the WebGL video quad detaches, scales to `~90vw`, and bends smoothly along top, bottom, and side edges like a billowing cloth/flag driven by scroll velocity while crossfading from duotone to full natural color before flattening into a `20px`-radius frame.

### D. 2.5D Depth-Map Project Grid (`#home-featured`, `/projects`)
- 12 homepage cards (19 on `/projects`) render synced WebGL planes mapped 1:1 to DOM grid slots.
- Each plane samples `home.webp` displaced by `home_depth.webp` along damped cursor offset, creating subtle volumetric head-tracking depth on hover without full 3D meshes.

### E. Multi-Stage Scroll-Choreographed Astronaut Tunnel
1. **Tablet Portal (`tablet.png` + `earth.webp`):** A 3D tablet frame acts as a spatial portal window framing a 3D astronaut above Earth's glowing blue horizon. Scrolling tilts and zooms the camera directly through the screen as the page background flips to `#000000`.
2. **Spatial 3D Typography & Chromatic Halo:** 3D text (*"STEP INTO A NEW WORLD..."*) scales past the camera while the astronaut tumbles inward through a glowing iridescent ring.
3. **Greeble Tesseract (`grid_structure_hd.buf` + `greeble_*.webp`):** Infinite dark metallic corridor with translucent Fresnel astronaut echoes; lighting shifts dynamically from cool cyan → fiery orange-red → barrel-rolling acid lime (`#c1ff00`) with anamorphic lens flares.
4. **Velocity Chromatic Dispersion & Supernova Wormhole:** Full-screen post-processing generates a wide rainbow chromatic-aberration ring with subtle horizontal scanline striations plus hyper-bloom as the lattice twists into a spiraling magenta/blue singularity (`tunnel_block_base/wall.buf`).
5. **Cobalt Sticker Corridor → Monitor Glass Shatter:** Exits into a bright `#1a2ffb` arched hallway with white decals (`stickers.png`), then bursts outward through a 3D desktop monitor (`desktop.png`), exploding dozens of refractive glass shards (`broken_glass.buf` + `broken_glass_animation.buf` + `glass_broken.ogg`) toward the camera.

### F. Cosmic CTA & About / Team Scenes
- **Cosmic CTA:** Astronaut center-frame with an animated RGB LED smiley visor (`face.png`), flanked by spinning refractive 3D diamonds (`diamond.buf`) with star glints and floating stickers.
- **About Hero & Crater:** Monumental `LUSION` text behind thousands of curl-noise-driven instanced spheres (`sphere_l/m/s/xs.buf`) with DoF bokeh, transitioning to a sculpted lunar valley (`terrain.buf`), volumetric god-ray beam (`fog.png`), and levitating baked boulders (`rock_0..3.buf`).
- **Team Point-Cloud & Data Rain:** Real-time 3D point-cloud busts (`edan.buf`, etc.) dissolving into falling vertical monospace glyphs (`font.png`) and glowing topographic contour lines (`terrain_lines.buf`).
- **Expertise Deck:** Stacked 3D tarot/playing cards (`cards/back.png`) deal and flip into 4 white capability cards looped behind by `line_capability.buf`.
