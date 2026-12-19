# PNS Alamgir – Karachi Harbour

A single-file 3D naval simulator built with Three.js (`0.160.0` from cdnjs) and Web Audio API. Designed for Android phone browsers and desktop browsers.

## Quick Deploy to GitHub Pages

1. Create a new public repository on GitHub.
2. Upload `index.html` to the root of the repository (and optionally this `README.md`).
3. Open **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose `main` and `/ (root)`, then click **Save**.
5. Wait about a minute, then open the published GitHub Pages URL on your phone or desktop.

## Controls

- **Mobile:** Drag the steering wheel to set rudder, tap telegraph notches (`FULL / HALF / SLOW / STOP / ASTN`), drag on the sea/sky to aim the 76mm gun (or orbit in `ORBIT` camera), tap `76MM` / `ASM` to switch weapons, `LOCK` to cycle targets, and hold `FIRE`.
- **Desktop:** `W`/`S` (or `↑`/`↓`) Engine Telegraph · `A`/`D` (or `←`/`→`) Rudder · `Space` Fire · `1`/`2` Switch Weapon · `L` Lock Target · `C` Camera · `H` Ship Horn · `M` Mute · `P`/`Esc` Pause.

## Build Android APK Automatically

After pushing to GitHub, open the **Actions** tab and select **Build Android APK**. Once the run finishes, download **PNS-Alamgir-Karachi-Harbour-APK** from the Artifacts section to get the installable `.apk` file.

## Adding New Levels

All map geometry, buoys, speed limits, docking berth, and enemy waves live in the `LEVELS` array at the top of the `<script>` inside `index.html`. Add another entry object to define Level 2, Level 3, and beyond.
