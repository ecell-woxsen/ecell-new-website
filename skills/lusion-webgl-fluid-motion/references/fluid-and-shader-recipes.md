# Fluid Simulation, Shader & R3F Recipes

Production patterns for Three.js (`r187`) + `@react-three/fiber` (`v9`) + `@react-three/postprocessing` (`v3`) + Lenis, aligned with Safe & Sure Projects (`--ss-abyss` `#06120C`, `--ss-signal` `#4DFF9A`, `--ss-spark` `#C6FF4D`).

---

## 1. Reflow-Free DOM-to-WebGL Sync + Zero-GC Damping

Never call `getBoundingClientRect()` or instantiate `new THREE.*` inside `useFrame`.

```ts
import * as THREE from 'three';

export interface TrackedRect {
  docTop: number;
  left: number;
  width: number;
  height: number;
}

export function measureDocumentRect(el: HTMLElement, scrollY: number): TrackedRect {
  const r = el.getBoundingClientRect();
  return { docTop: r.top + scrollY, left: r.left, width: r.width, height: r.height };
}

/** Frame-rate independent exponential damping (zero-GC). */
export function damp(current: number, target: number, lambda: number, dt: number): number {
  return THREE.MathUtils.lerp(current, target, 1 - Math.exp(-lambda * Math.min(dt, 0.05)));
}

/** Syncs a unit PlaneGeometry mesh (1x1) to a DOM slot in pixel-space ortho or calibrated frustum. */
export function syncMeshToDomRect(
  mesh: THREE.Object3D,
  rect: TrackedRect,
  smoothScrollY: number,
  viewportW: number,
  viewportH: number
) {
  const screenTop = rect.docTop - smoothScrollY;
  mesh.position.set(
    rect.left + rect.width * 0.5 - viewportW * 0.5,
    -(screenTop + rect.height * 0.5 - viewportH * 0.5),
    0
  );
  mesh.scale.set(rect.width, rect.height, 1);
}
```

---

## 2. Lightweight Quarter-Res Ping-Pong Velocity Buffer + Distortion Pass

Captures pointer velocity as a smooth advected fluid wake at `1/4` resolution (`HalfFloatType`), costing < 0.3ms on desktop GPUs. Use it to warp energy fields, background routes, or subtle chromatic fringes.

### A. Ping-Pong Velocity Update Fragment Shader (`velocityAdvect.frag.glsl`)

```glsl
precision highp float;

uniform sampler2D uPrevVelocity;
uniform vec2 uPointer;       // Normalized [0..1]
uniform vec2 uPointerDelta;  // Velocity vector
uniform float uAspect;
uniform float uDecay;        // e.g. 0.92
uniform float uRadius;       // e.g. 0.065
uniform float uDt;

varying vec2 vUv;

void main() {
  vec2 prev = texture2D(uPrevVelocity, vUv).xy;

  // Semi-Lagrangian self-advection + gentle viscous spread
  vec2 advectedUv = clamp(vUv - prev * uDt * 0.12, vec2(0.001), vec2(0.999));
  vec2 vel = texture2D(uPrevVelocity, advectedUv).xy * uDecay;

  // Aspect-corrected radial pointer splat
  vec2 diff = vUv - uPointer;
  diff.x *= uAspect;
  float d2 = dot(diff, diff);
  float splat = exp(-d2 / max(uRadius * uRadius, 0.0001));

  vel += uPointerDelta * splat;
  vel = clamp(vel, vec2(-2.5), vec2(2.5));

  gl_FragColor = vec4(vel, length(vel), 1.0);
}
```

### B. Fluid Distortion + Blue-Noise Dither Post-Pass (`fluidPost.frag.glsl`)

```glsl
precision highp float;

uniform sampler2D uSceneTex;
uniform sampler2D uVelocityTex;
uniform float uTime;
uniform float uDistortStrength; // e.g. 0.035
uniform float uChromaticAmount; // e.g. 0.012 (0.0 when static / reduced motion)
uniform vec3 uWakeTint;         // Safe & Sure: vec3(0.30, 1.0, 0.60) (--ss-signal)

varying vec2 vUv;

// Interleaved gradient noise eliminates 8-bit dark-mode banding without an extra texture
float interleavedGradientNoise(vec2 fragCoord, float frameSeed) {
  vec2 p = fragCoord + fract(frameSeed) * 5.588238;
  return fract(52.9829189 * fract(dot(p, vec2(0.06711056, 0.00583715))));
}

void main() {
  vec2 vel = texture2D(uVelocityTex, vUv).xy;
  float speed = length(vel);

  vec2 uvBase = vUv - vel * uDistortStrength;
  vec2 chromaOffset = vel * uChromaticAmount;

  float r = texture2D(uSceneTex, clamp(uvBase + chromaOffset, 0.0, 1.0)).r;
  float g = texture2D(uSceneTex, clamp(uvBase, 0.0, 1.0)).g;
  float b = texture2D(uSceneTex, clamp(uvBase - chromaOffset, 0.0, 1.0)).b;

  vec3 col = vec3(r, g, b);

  // Subtle signal-tinted wake only where energy moves
  col += uWakeTint * smoothstep(0.05, 0.85, speed) * 0.06;

  // 1/255 dithering prevents banding on #06120C abyss gradients
  float dither = (interleavedGradientNoise(gl_FragCoord.xy, uTime * 60.0) - 0.5) / 255.0;
  gl_FragColor = vec4(col + dither, 1.0);
}
```

---

## 3. Full 2D Navier-Stokes GPGPU Fluid Solver (Pass Order & Kernels)

Use when true incompressible swirling vortices (smoke, coolant flow, current turbulence) are required on `High` / `Mid` tiers. Maintain `HalfFloatType` ping-pong FBO pairs for `velocity`, `pressure`, and `density`, plus single targets for `curl` and `divergence` (all at `1/4` or `1/6` viewport resolution).

**Per-Frame Pass Order:**
1. **Curl:** `curl = 0.5 * (dVy/dx - dVx/dy)`
2. **Vorticity Confinement:** Restore small-scale swirls lost to grid diffusion: `v += vorticityStrength * dt * normalize(grad(|curl|)) * curl`
3. **Splat (Pointer / Scroll Impulse):** Add Gaussian velocity & optional density impulse at pointer UV.
4. **Divergence:** `div = 0.5 * ((vR.x - vL.x) + (vT.y - vB.y))`
5. **Clear / Damp Pressure:** `pressure *= 0.8`
6. **Jacobi Pressure Solve (16–24 iterations High, 8 Mid):** `pNew = (pL + pR + pB + pT - div) * 0.25`
7. **Gradient Subtraction:** `v -= 0.5 * vec2(pR - pL, pT - pB)` (enforces divergence-free incompressible swirls)
8. **Advection (Velocity + Density):** Trace backward `uv - vel * dt * texelSize` and decay (`0.985` velocity, `0.95` density).

```glsl
// Key Kernel: Vorticity Confinement + Jacobi Pressure + Gradient Subtraction
// 1) Curl
float L = texture2D(uVelocity, vUv - vec2(uTexel.x, 0.0)).y;
float R = texture2D(uVelocity, vUv + vec2(uTexel.x, 0.0)).y;
float T = texture2D(uVelocity, vUv + vec2(0.0, uTexel.y)).x;
float B = texture2D(uVelocity, vUv - vec2(0.0, uTexel.y)).x;
float curl = 0.5 * (R - L - T + B);

// 2) Vorticity Force
vec2 force = 0.5 * vec2(abs(T_curl) - abs(B_curl), abs(R_curl) - abs(L_curl));
force /= length(force) + 0.0001;
force *= uCurlStrength * C;
vel += force * uDt;

// 3) Jacobi Pressure Iteration
float pL = texture2D(uPressure, vUv - vec2(uTexel.x, 0.0)).x;
float pR = texture2D(uPressure, vUv + vec2(uTexel.x, 0.0)).x;
float pB = texture2D(uPressure, vUv - vec2(0.0, uTexel.y)).x;
float pT = texture2D(uPressure, vUv + vec2(0.0, uTexel.y)).x;
float div = texture2D(uDivergence, vUv).x;
float p = (pL + pR + pB + pT - div) * 0.25;

// 4) Gradient Subtraction
vec2 v = texture2D(uVelocity, vUv).xy - 0.5 * vec2(pR - pL, pT - pB);
```

---

## 4. 2.5D Depth-Map Card Parallax + X-Ray Reveal (`home_depth.webp` Pattern)

Replicates Lusion's Featured Work card hover depth while adding Safe & Sure's `S06` X-ray schematic layer reveal.

```glsl
precision highp float;

uniform sampler2D uColorMap;
uniform sampler2D uDepthMap;    // Grayscale depth [0..1]
uniform sampler2D uXrayMap;     // Line-art / internal wiring pass
uniform vec2 uPointerOffset;    // Damped [-1..1] relative to card center
uniform float uHover;           // Damped [0..1]
uniform float uDepthScale;      // e.g. 0.028

varying vec2 vUv;

void main() {
  float depth = texture2D(uDepthMap, vUv).r;
  // Foreground (depth -> 1.0) shifts opposite to background (depth -> 0.0)
  vec2 parallaxUv = clamp(vUv + uPointerOffset * (depth - 0.5) * uDepthScale * uHover, 0.0, 1.0);

  vec4 photo = texture2D(uColorMap, parallaxUv);
  vec4 xray  = texture2D(uXrayMap, parallaxUv);

  // Radial cursor-focused or diagonal X-ray reveal
  float revealMask = smoothstep(0.0, 1.0, uHover * 0.85);
  vec3 finalCol = mix(photo.rgb, photo.rgb * 0.35 + xray.rgb * 1.35, revealMask * xray.a);

  gl_FragColor = vec4(finalCol, 1.0);
}
```

---

## 5. Scroll-Velocity Curved Cloth Plane Warp (Showreel Transition)

Needs a subdivided `PlaneGeometry(1, 1, 28, 28)` so vertices bend smoothly like Lusion's `PLAY REEL` transition.

```glsl
// Vertex Shader
uniform float uScrollVelocity; // Signed Lenis velocity
uniform float uBendProgress;   // 0.0 flat -> 1.0 peak curve -> 0.0 settled
varying vec2 vUv;

void main() {
  vUv = uv;
  vec3 pos = position;

  // Parabolic bow across X and Y proportional to scroll velocity
  float edgeMask = sin(uv.x * 3.14159265) * sin(uv.y * 3.14159265);
  float curve = clamp(uScrollVelocity * 0.08, -0.35, 0.35) * uBendProgress;

  pos.z += edgeMask * abs(curve) * 0.45;
  pos.y += sin(uv.x * 3.14159265) * curve * 0.25;

  gl_Position = projectionMatrix * modelViewMatrix * vec4(pos, 1.0);
}
```

---

## 6. Zero-GC Pointer-Reactive Magnetic `InstancedMesh` Cluster

Replicates Lusion's Hero 3D cross cluster without GC churn.

```tsx
// Pre-allocated once outside useFrame
const _dummy = new THREE.Object3D();
const _delta = new THREE.Vector3();
const _target = new THREE.Vector3();

// Inside useFrame((_, dt) => ...):
for (let i = 0; i < count; i++) {
  const b = bodies[i]; // { rest: Vector3, pos: Vector3, vel: Vector3, rot: Euler, spin: Vector3 }
  _delta.subVectors(b.pos, pointerWorld);
  const dist = _delta.length();

  if (dist < 1.8 && dist > 0.001) {
    const force = (1.0 - dist / 1.8) * 14.0 * dt;
    b.vel.addScaledVector(_delta.normalize(), force);
    b.spin.x += pointerVel.y * force * 0.4;
    b.spin.y += pointerVel.x * force * 0.4;
  }

  // Damped spring back to rest orbit (critical damping, no bouncy overshoot)
  _target.subVectors(b.rest, b.pos);
  b.vel.addScaledVector(_target, 6.5 * dt);
  b.vel.multiplyScalar(Math.exp(-5.2 * dt));
  b.pos.addScaledVector(b.vel, dt);

  b.rot.x += b.spin.x * dt;
  b.rot.y += b.spin.y * dt;
  b.spin.multiplyScalar(Math.exp(-3.5 * dt));

  _dummy.position.copy(b.pos);
  _dummy.rotation.copy(b.rot);
  _dummy.updateMatrix();
  meshRef.current.setMatrixAt(i, _dummy.matrix);
}
meshRef.current.instanceMatrix.needsUpdate = true;
```

---

## 7. Analytic 3D Curl Noise (Volumetric Swirl Particles)

Drives divergence-free fluid particle orbits in the vertex shader with zero FBO cost (ideal for `S07` closing clouds or `S05` ambient tags).

```glsl
// Minimal finite-difference 3D curl of simplex/value noise potential
vec3 curlNoise(vec3 p) {
  const float e = 0.05;
  vec3 dx = vec3(e, 0.0, 0.0);
  vec3 dy = vec3(0.0, e, 0.0);
  vec3 dz = vec3(0.0, 0.0, e);

  // Replace snoiseVec3(p) with any 3-component simplex noise returning vec3
  vec3 p_x0 = snoiseVec3(p - dx); vec3 p_x1 = snoiseVec3(p + dx);
  vec3 p_y0 = snoiseVec3(p - dy); vec3 p_y1 = snoiseVec3(p + dy);
  vec3 p_z0 = snoiseVec3(p - dz); vec3 p_z1 = snoiseVec3(p + dz);

  float x = (p_y1.z - p_y0.z) - (p_z1.y - p_z0.y);
  float y = (p_z1.x - p_z0.x) - (p_x1.z - p_x0.z);
  float z = (p_x1.y - p_x0.y) - (p_y1.x - p_y0.x);

  return normalize(vec3(x, y, z) / (2.0 * e));
}
```

---

## 8. Tier Degradation Matrix

| Feature | High Tier | Mid Tier | Low / `prefers-reduced-motion` |
|---|---|---|---|
| **DPR** | `min(dpr, 2)` | `min(dpr, 1.5)` | `1` |
| **Fluid Solver** | Quarter-res `HalfFloatType` (or NS 16 Jacobi) | Eighth-res velocity buffer only | Disabled (`0` FBO passes) |
| **Particles / Instances** | `100%` count | `40%` count | Static still / pre-baked `.webm` byt |
| **Post Stack** | Selective Bloom + Velocity Chroma + Dither | Selective Bloom + Dither | CSS/Canvas still + crossfade |
