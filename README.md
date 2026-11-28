# Auto Addict

A 3D arcade racing game that runs entirely in the browser — one HTML file, no build step, no assets to download.
Built with [Three.js](https://threejs.org/).

## Play

Open `index.html` in a modern browser (Chrome, Edge, Safari, Firefox). An internet connection is needed the first time so the page can load Three.js from the jsDelivr CDN.

## Features

- **4 cars** with their own body shapes and handling — Vortex GT, Apex R, Kestrel RS and Brute V8 — and 7 paint colours
- **4 tracks**
  - **Sunset Valley** — rolling hills, pine forests and a golden-hour sky
  - **Azure Coast** — coastal roads and a cable-stayed bridge across a bay
  - **Marina Night** — a night street circuit along a city harbour, with plazas, sculptures and neon
  - **Alpine Pass** — a snowy mountain pass that climbs 86 m through tight bends, with rock walls at the roadside
- 3-lap races against three AI drivers (Luca Ferrandi, Daniel Rourke, Kenji Takamura) with racing lines, overtaking and rubber-banding
- Drifting, nitro, tyre smoke, skid marks, sparks and collisions
- Car damage: scratches, dents, a loose rear wing and engine smoke, with a damage meter
- Rear-view mirror, three camera views, minimap, live standings and a speedometer
- Synthesized engine sound, theme music and UI effects (Web Audio — no audio files)

## Controls

| Key | Action |
| --- | --- |
| W / ↑ | Throttle |
| S / ↓ | Brake / reverse |
| A D / ← → | Steer |
| Space | Handbrake (drift) |
| Shift | Nitro (3 s of boost, ~35 s to recharge) |
| C | Change camera |
| V | Toggle rear-view mirror |
| Esc | Pause menu (restart, change car, change track) |
| R | Restart race |
| M | Mute |

**On phones and tablets** the game switches to touch controls: throttle is automatic, ◀ and ▶ sit on the left and right edges, BRAKE (hold to reverse) and NITRO sit just inside them, and II pauses. Turn on TILT in the pause menu to steer by tilting the phone. Races play in landscape.

A gamepad also works (left stick, triggers, A for nitro, X for handbrake).
