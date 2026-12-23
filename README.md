# AR HELI — AeroSpatial AR (`v2.0-XR`)

Single-file WebXR mixed-reality helicopter logistics game built with **XR Blocks (`xrblocks` v0.14.1) + Three.js**, upgraded to follow Warren's **VR, XR, and AR Design Guidelines** and **MIT Reality Hack 2027 Style Guide**.

## Files
- `index.html` — Upgraded, self-contained WebXR + Desktop Simulator build (`v2.0-XR`).
- `archive/index_v1.15_original.html` — Original untouched backup before upgrades.

## Key Upgrades Applied (from Guidelines & Handoff Brief)
1. **Bug & Stability Fixes**
   - Fixed rotor animation targeting the cloned live helicopter instance (plus subtle spinning rotor blur disc fallback).
   - Converted all flight physics (gravity, lift, cyclic thrust, yaw, drag) to frame-rate-independent `deltaTime` integration for 60 / 72 / 90 / 120 FPS consistency.
   - Added **Hover Assist (ON by default)** so the helicopter smoothly holds altitude in AR space unless you toggle Manual Collective mode.
   - Fixed `processRepairs()` so critical damage runs a single clean 4.5 s repair countdown instead of firing infinite overlapping timers.
   - Made **Raw Depth Mesh** opt-in on launch (defaulting to Safe Auto-Deploy) to prevent the Galaxy XR "two white dots" stall, and disposed the landing-page logo WebGL context on launch to save battery/thermals.
   - Auto-normalized GLB model bounding boxes to exact real-world tabletop AR dimensions (`0.34 m` helicopter span, `0.56 m` helipad) with live `GLB / FALLBACK` diagnostics.
2. **Spatial Ergonomics & Hardware Modes**
   - Repositioned the 3D SpatialPanel into the **1.55 m comfort viewing distance** with a slight downward gaze angle (instead of forcing upward neck tilt).
   - Added **Display Optics Toggle**: **Passthrough Mode** (translucent dark frosted cards for Galaxy XR / Quest) vs. **Optical AR Mode** (black = transparent, high-contrast luminous borders/text for **XREAL Aura**).
   - Added one-action **Recenter View** (`R` / Stadia `Y` or `Menu` / 3D HUD button) to re-anchor stage and HUD directly in front of the user.
   - Enforced the **2-font rule**: `Rubik Glitch` for titles/brand headers only, paired with clean `Space Grotesk` sans-serif for telemetry and buttons.
3. **Depth Perception, Multimodal Input & Accessibility (W3C WAI / XAUR)**
   - Added a **vertical altitude laser tether**, **ground target shadow reticle**, **3D waypoint guidance arrow**, **underslung cargo visual**, and **soft AR boundary ring** so depth and mission status stay clear visually even with sound muted.
   - Added a procedural Web Audio rotor synthesizer fallback if external MP3s fail CORS/offline, gated strictly behind user gesture.
   - Added `aria-live` semantic status announcements, Reduced Motion toggle, and a collapsible Desktop/Accessibility companion HUD.

## Controls
| Action | Meta Quest 3 Controllers | PS4 DualShock 4 / Stadia | Keyboard Fallback |
| --- | --- | --- | --- |
| Lift (Up / Down) | Left Stick (Up / Down) | Left Stick Y | `W` / `S` or `Space` / `Shift` |
| Pitch & Roll (Fly) | Right Stick | Right Stick | Arrow Keys (`↑↓←→`) or `I/J/K/L` |
| Yaw (Rotate) | Left Stick (Left / Right) | `L1` / `R1` | `Q` / `E` or `A` / `D` |
| Engine Start / Shutdown | Right `A` (or Trigger on 3D HUD) | `✕` / `A` | `Enter` |
| Background Music | Right `B` | `○` / `B` | `M` |
| Toggle Hover Assist | Left `X` | `□` / `X` | `H` |
| Recenter Stage & HUD | Left `Y` | `△` / `Y` or `Options` | `R` |
| Stage Height (+10 / -10 cm) | Right Grip / Left Grip | D-Pad Up / Down | `]` / `[` |
| Toggle Optics (Passthrough / XREAL Aura) | Trigger on 3D HUD | — (3D HUD) | `O` |
