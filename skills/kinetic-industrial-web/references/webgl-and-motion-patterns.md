# WebGL, Shader & Motion Implementation Patterns

Use these patterns when building Next.js / React + Three.js sites in this style.

---

## 1. Persistent Canvas + Accessible DOM Layer

Never mount separate WebGL contexts per section. Keep **one** fixed WebGL canvas at the root and render semantic DOM content above it.

```tsx
// app/layout.tsx or ClientShell.tsx
'use client';

import dynamic from 'next/dynamic';

// Prevent Three.js from blocking SSR / initial LCP paint
const StageCanvas = dynamic(() => import('@/components/webgl/StageCanvas'), {
  ssr: false,
});

export function ClientShell({ children }: { children: React.ReactNode }) {
  return (
    <>
      <div
        aria-hidden="true"
        className="pointer-events-none fixed inset-0 z-0"
      >
        <StageCanvas />
      </div>
      <main className="relative z-10">{children}</main>
    </>
  );
}
```

---

## 2. Reflow-Free DOM-to-WebGL Synchronization

Calling `el.getBoundingClientRect()` inside `requestAnimationFrame` forces layout recalculation and causes frame drops. Instead:
1. Measure DOM elements **only** on `ResizeObserver` / `window.resize` (and route changes), storing document-relative `{ top, left, width, height }`.
2. Inside the RAF loop, compute screen position mathematically using the current smoothed scroll `y`:

```ts
export interface TrackedRect {
  docTop: number;
  left: number;
  width: number;
  height: number;
}

export function measureDocumentRect(el: HTMLElement, scrollY: number): TrackedRect {
  const rect = el.getBoundingClientRect();
  return {
    docTop: rect.top + scrollY,
    left: rect.left,
    width: rect.width,
    height: rect.height,
  };
}

// Inside RAF (zero DOM reads!):
export function syncPlaneToRect(
  mesh: THREE.Mesh,
  tracked: TrackedRect,
  smoothScrollY: number,
  viewportW: number,
  viewportH: number
) {
  const screenTop = tracked.docTop - smoothScrollY;
  const x = tracked.left + tracked.width * 0.5 - viewportW * 0.5;
  const y = -(screenTop + tracked.height * 0.5 - viewportH * 0.5);

  mesh.position.set(x, y, 0);
  mesh.scale.set(tracked.width, tracked.height, 1);
}
```

---

## 3. Zero-GC Render Loop & GPU Tiering

Pre-allocate reusable math objects outside the animation loop and scale fidelity to the user's device:

```ts
// Pre-allocated outside RAF — never `new THREE.Vector3()` per frame
const _pointer = new THREE.Vector2();
const _targetPointer = new THREE.Vector2();

export function getQualityTier(): 'high' | 'medium' | 'static' {
  if (typeof window === 'undefined') return 'static';
  if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) {
    return 'static';
  }
  const cores = navigator.hardwareConcurrency ?? 4;
  const dpr = window.devicePixelRatio ?? 1;
  if (cores <= 2) return 'static';
  if (cores <= 4 && dpr > 2) return 'medium';
  return 'high';
}

// Cap DPR at 2.0 to avoid 4x pixel fill-rate penalties on Retina displays
renderer.setPixelRatio(Math.min(window.devicePixelRatio, tier === 'high' ? 2 : 1.5));
```

---

## 4. Signature GLSL Shader Techniques

### A. Tactile Fresnel + Subtle Scanline / Grain Fragment Shader
Combines Anduril's crisp tactical wireframe/Fresnel edge readouts with Active Theory's film-grain cohesion so 3D geometry blends into `#000000` OLED canvases:

```glsl
uniform float uTime;
uniform vec3 uBaseColor;
uniform vec3 uRimColor;
uniform float uGrainIntensity;

varying vec3 vNormalWorld;
varying vec3 vViewDir;
varying vec2 vUv;

float hash12(vec2 p) {
  vec3 p3 = fract(vec3(p.xyx) * 0.1031);
  p3 += dot(p3, p3.yzx + 33.33);
  return fract((p3.x + p3.y) * p3.z);
}

void main() {
  float fresnel = pow(1.0 - max(dot(normalize(vNormalWorld), normalize(vViewDir)), 0.0), 3.0);
  vec3 color = mix(uBaseColor, uRimColor, fresnel * 0.85);

  // Subtle horizontal telemetry scanline
  float scan = sin(gl_FragCoord.y * 1.5 + uTime * 2.0) * 0.015;
  // Film grain prevents 8-bit dark-mode color banding
  float grain = (hash12(gl_FragCoord.xy + fract(uTime) * 100.0) - 0.5) * uGrainIntensity;

  gl_FragColor = vec4(color + scan + grain, 1.0);
}
```

### B. Scroll-Driven Camera & Uniform Playhead
Map normalized section progress (`0.0 -> 1.0`) to deterministic camera offsets and material transitions rather than triggering one-shot CSS timers:

```ts
// Smooth exponential damping (frame-rate independent)
function damp(current: number, target: number, lambda: number, dt: number): number {
  return THREE.MathUtils.lerp(current, target, 1 - Math.exp(-lambda * dt));
}
```

---

## 5. Mechanical Motion & Easing Curves

Avoid playful/bouncy springs (`cubic-bezier(0.34, 1.56, 0.64, 1)`). Use **engineered deceleration** that starts with high velocity and locks crisply into place:

- **Primary UI Reveal / Drawer / Panel:** `cubic-bezier(0.16, 1, 0.3, 1)` (`350ms`–`600ms`)
- **Tactile Hover / Button Invert / Status Tick:** `cubic-bezier(0.22, 1, 0.36, 1)` (`150ms`–`220ms`)
- **Hairline Border Draw / Scan Sweep:** `linear` or `cubic-bezier(0.4, 0, 0.2, 1)` (`400ms`–`700ms`)

### Reduced Motion Contract
Always wrap scroll-jacking, continuous shader motion, and text scrambles with:
```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```
