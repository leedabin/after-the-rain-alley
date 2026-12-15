# After the Rain Alley (비 갠 골목, 해질녘)

A narrow Korean residential alley just after the rain, at dusk, rendered in real time in the browser with Three.js. You walk through it in first person, or switch on the auto-walk.

No external 3D models or photo textures are used. Every building, prop and texture is generated in code at load time.

**Live demo: https://leedabin.github.io/after-the-rain-alley/**

![end of the alley](docs/end.jpg)

## Run it

It is a single `index.html`. Three.js (r170) loads from jsDelivr through an import map.

```bash
npx serve .        # or: python3 -m http.server
```

Open the printed URL. The live version is deployed with GitHub Pages from the `main` branch, root folder: https://leedabin.github.io/after-the-rain-alley/

## Controls

| Input | Action |
|---|---|
| Drag | Look around |
| WASD / arrow keys | Walk (Shift to walk faster) |
| Touch joystick (bottom left) | Walk on phones |
| Auto-walk button (top right) | Turn the auto-walk on or off |

The quality menu at top right sets resolution, AO and reflection size. If the first seconds run below 28 fps, quality steps down on its own.

## What's in it

- **Scene**: red-brick and tiled villas (다세대 빌라), pilotis parking, block walls with metal gates, window security bars, yellow gas pipes, wall-mounted AC units, styrofoam planters, a red rubber basin, trash bags, a convex traffic mirror, a CCTV sign, a persimmon tree, neighborhood shop signs, utility poles with tangled cables and cable coils, distant apartment towers and a red neon church cross, and a car with its headlights on.
- **Sky**: magic-hour sky with ray-marched cumulus clouds, baked once into a cubemap that also lights the scene (PMREM).
- **Wet road**: planar reflections with roughness-dependent blur and vertical streaking, procedural puddles with drip ripples, and drying patches.
- **Weathering**: rain streaks, damp wall bottoms and moss, done in shader from world position so no tiling shows.
- **Post-processing**: HDR pipeline, GTAO, bloom, auto exposure (log-average luminance), ACES tone mapping, barrel distortion, chromatic aberration, vignette, film grain and a light split-tone grade.
- **Camera**: first person at eye height, with head bob and slight hand-held shake.

## Limits

- Geometry is mostly boxes. Trees and cars are simple.
- There is no true global illumination. Indirect light is approximated with sky lighting, point lights and AO.
- The screenshots in `docs/` were rendered without a GPU at low resolution, so they show lower sky quality than a real browser.
