# Desi Horror: Haveli 1998 (Vertical Slice)

A lightweight, **zero-dependency WebGL + Web Audio API** first-person Indian survival-escape horror prototype designed for instant desktop/tablet testing and direct packaging into an **Android APK** for Google Play.

## Quick Start (Local)

1. **Windows one-click**: Double-click `start_game.bat`.
2. **Or via Python**:
   ```bash
   python serve.py
   ```
   - Desktop: `http://localhost:8080`
   - Phone / Tablet (same Wi-Fi): open the LAN IP printed in the terminal (e.g. `http://192.168.1.x:8080`).
3. **Or open directly**: Since the project uses modular classic scripts with zero build step and zero external assets, even opening `index.html` directly in a modern browser works offline.

## Controls

| Action | Desktop | Touch / Mobile |
|---|---|---|
| Move | `WASD` / Arrow Keys | Virtual left joystick |
| Look | Mouse (PointerLock or drag) | Drag on right side of screen |
| Sprint | `Shift` | Hold `RUN` button |
| Interact / Hide | `E` | `E` button |
| Flashlight | `F` | `🔦` button |
| Strike Matchstick | `R` or Right-Click | `🔥` button |
| Hold Breath (Hiding) | Hold `Space` | Hold `HOLD` button |
| Tuning / Debug Overlay | `` ` `` / `~` | Toggle via keyboard |

## Gameplay Loop (1–3 min Escape Slice)

1. **East Parlor (`Baithak`)**: Find the **Brass Courtyard Key** on the carved teak table beside the oil diya and 1998 August calendar.
2. **South-East Kitchen (`Rasoi`)**: Pick up the **Kerosene Can** on the clay counter.
3. **South-West Locked Storehouse (`Kothri`)**: Unlock the teakwood door with the **Brass Key** (rattling it without the key spikes noise!) and grab the **Fuse / Latch Bolt**.
4. **North Main Haveli Gate**: Apply all 3 items to unseal and swing open the rusted iron double gate, then escape into the monsoon rain.
5. **Avoid "Chhaya"**: Listen for *ghungroo* ankle bells, light flicker, and heartbeat cues. Hide inside the **NW/NE Wooden Almirahs** or behind the **South Velvet Curtain** and hold your breath!

## Architecture

- `src/math.js` — Vec3/Mat4 helpers, circle-vs-AABB sliding collision, segment-vs-AABB LOS occlusion.
- `src/textures.js` — Procedural canvas textures (weathered haveli lime plaster, wet terracotta tiles, carved teakwood, rusted iron, velvet zari curtain, 1998 calendar, kerosene label, antique brass).
- `src/renderer.js` — Custom WebGL 1.0 horror shader (moonlight hemisphere, lightning flash, flashlight spotlight, warm pulsing matchstick light, 6 pooled dynamic point lights, `FogExp2`, monsoon rain streaks & dust motes).
- `src/audio.js` — Procedural Web Audio API soundscape (monsoon rain bed, dissonant tanpura drone, rolling thunder, footsteps, flashlight click, match strike, *ghungroo* ankle bells, lock rattle, door creak, heartbeat, gasp, chase & jump-scare stings).
- `src/level.js` — 1998 Indian Haveli builder (courtyard with tulsi chaura & stone well, pillared verandah, hanging brass bell, Baithak, Rasoi, locked Kothri, main gate, hiding spots, pickups, patrol waypoints).
- `src/state.js` — Puzzle/key/gate state machine, resources, noise meter, hiding breath state, and `~` tuning config.
- `src/lighting.js` — Flashlight battery drain & proximity/low-battery flicker, matchstick burn curve, oil diya flicker, lightning timer.
- `src/player.js` — First-person desktop + touch controller with collision sliding, head bob, stamina, and interactions.
- `src/stalker.js` — "Chhaya" AI state machine (`PATROL`, `PAUSE`, `INVESTIGATE`, `CHASE`, `SEARCH`), glowing-eye silhouette mesh, and jump-scare sequence.
- `src/ui.js` — Minimal diegetic HUD, VHS timestamp, film grain, vignette, slit-hide overlay, touch joystick/buttons, and `~` debug panel.
- `src/main.js` — Fixed-capped game loop, animations, camera shake, and scene orchestration.

## Building an Android APK

See [ANDROID_APK_GUIDE.md](./ANDROID_APK_GUIDE.md) for both:
- **Zero-install Cloud APK build** via the included `.github/workflows/build-apk.yml`
- **Local Capacitor + Android Studio build** for APK & Google Play `.aab` bundles.
