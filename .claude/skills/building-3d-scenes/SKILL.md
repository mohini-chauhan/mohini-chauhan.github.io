---
name: building-3d-scenes
description: Use when writing or changing three.js or React Three Fiber code in src/room/, including meshes, materials, lights, cameras, textures, hotspots, post-processing and dioramas.
---

# Building 3D scenes

## Overview

The 3D code must be code Mohini can explain line by line. It must also be accessible and light on the GPU.

## Rules

- Write React Three Fiber JSX. In comments and lessons, name the three.js class that each element creates.
- Only build what the current lesson needs: at most three new 3D ideas per lesson (doc 13).
- If a spec is unclear, match the prototype's behaviour (`reference/prototype/control-room.html`). Do not copy its code without explaining it.
- UI is DOM over the canvas: panels, tooltips, menus and buttons. Never draw them in 3D.
- Every hotspot is also in the keyboard hotspot menu (doc 05). Both read the one registry in `hotspots/registry.ts`.
- Colours come from `src/room/scene/colors.ts`, which mirrors `tokens.css`.
- Dispose of any texture, geometry or material you create outside JSX, in the effect cleanup.
- Lazy-load dioramas with `React.lazy` and `<Suspense>`.
- Respect `prefers-reduced-motion`: no flights, drift, blinking or auto-rotate (doc 08).
- Cap the device pixel ratio at 2. Instance repeated meshes.
- Animate 3D objects with `useFrame`. Motion (Framer Motion) is for DOM UI only.

## Testing

- e2e runs Chromium with the SwiftShader flags from `playwright.config.ts`.
- The canvas has `role="img"` and an `aria-label` from `ui.canvasLabel`.
- Every page loads with no console errors.
