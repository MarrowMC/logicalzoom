# Changelog

All notable changes to this unofficial Marrow port of Logical Zoom are recorded here.

## 2026-12-26 v0.0.2

### Highlights

- **Mod Menu Metadata and Icon**: Logical Zoom now displays its upstream icon, description, author and contributor credits, and project links (GitHub, Upstream, Modrinth, and CurseForge) inside Mod Menu. ([#2](https://github.com/MarrowMC/logicalzoom/pull/2))

### Controls & Assets

#### Improvements

- Added `MCAT` manifest metadata in `marrow.blood` (`description`, `icon: "assets/logical_zoom/icon.png"`, `repo`, `homepage`, `issues`, `authors`, `contributors`, `links`, `namespaces: ["logical_zoom"]`, and `has_config_screen: false`, since the zoom key is rebound in vanilla Options -> Controls -> Key Binds). ([#2](https://github.com/MarrowMC/logicalzoom/pull/2))
- Bumped `sdk` to `^0.3.8` for Marrow `v0.3.8` / `v0.3.9` compatibility while keeping minimal client-only capabilities (`caps: [.Render, .Input]`). ([#2](https://github.com/MarrowMC/logicalzoom/pull/2))

**Full Changelog**: https://github.com/MarrowMC/logicalzoom/compare/v0.0.1...v0.0.2

## 2026-12-25 v0.0.1

### Highlights

- **Hold-to-Zoom Keybind**: Hold `C` to zoom in on distant targets and release to snap back to your exact prior view. Rebind `Toggle Zoom` under `Logical Zoom` in Options -> Controls -> Key Binds; it saves to `options.txt` and never triggers while chat, inventory, or pause screens are open. ([#1](https://github.com/MarrowMC/logicalzoom/pull/1))
- **Exact Optical Zoom**: Scales the world projection by `1 / 0.23` (`2 * atan(tan(fov / 2) / (1 / 0.23))`) relative to your live FOV, including custom `Options.fov`, sprint, speed, spyglass, and fluid modifiers, while keeping the 2D HUD and viewmodel FOV unzoomed. ([#1](https://github.com/MarrowMC/logicalzoom/pull/1))
- **Cinematic Smooth Camera**: Turns on vanilla `Options.smoothCamera` for smooth panning while you hold zoom, then restores your exact prior setting (`true` or `false`) when you release, open a screen, disconnect, or quit. ([#1](https://github.com/MarrowMC/logicalzoom/pull/1))
- **Hidden First-Person Hand**: Hides your first-person hands and held items while zooming in first-person for an unobstructed view, while leaving `ScreenEffectRenderer` overlays (such as fire) and `F5` third-person views intact. ([#1](https://github.com/MarrowMC/logicalzoom/pull/1))

### Camera & Zoom

#### Improvements

- Added the clean-room, zero-allocation zoom state machine and exact upstream `v0.0.37` projection-matrix FOV math (`zoomLevel = 0.23`, `70` deg -> `18.2976` deg, `90` deg -> `25.9055` deg, fail-closed on non-finite or out-of-range FOV) in `zoom.blood`. ([`7702d4e`](https://github.com/MarrowMC/logicalzoom/commit/7702d4edce3b4c7729ec0331fc4cf8c6099dfd5f))
- Wired `on_frame_begin`, `on_client_tick`, `on_init`, and `on_shutdown` in `lib.blood` to `Gpu.camera_state`, `Gpu.set_fov`, `Gpu.set_smooth_camera_override` (`FORCE_ON` / `INHERIT`), and `Gpu.set_hand_hidden`, gated on `CAMERA_FLAG_IN_WORLD | CAMERA_FLAG_INITIALIZED`, `!CAMERA_FLAG_PANORAMIC`, and `CAMERA_TYPE_FIRST_PERSON`, with `@budget(max_heap_allocs: 0)` and boxed `marrow.StateLease<std.Box<LiveState>>` state. ([#1](https://github.com/MarrowMC/logicalzoom/pull/1))
- Narrowed `marrow.blood` to minimal client-only capabilities (`caps: [.Render, .Input]`) and `sdk: "^0.3.7"` (requires Marrow `v0.3.8+` / post-`v0.3.7` runtime with `MarrowMC/marrow#611`, `SDK_SCHEMA_HASH = 0x0B4908A82CFC5FD9`). ([#1](https://github.com/MarrowMC/logicalzoom/pull/1))
- Kept active overrides self-healing across host resets, silent while idle, and composable with other mod slots' per-slot camera overrides. ([#1](https://github.com/MarrowMC/logicalzoom/pull/1))

### Controls & Assets

#### Improvements

- Added declarative `MCNT` `TBL_KEYBIND` registration for `logical_zoom:zoom` (`key.logical_zoom.zoom`, default `C` / GLFW `67`, category `key.category.logicalzoom.logical_zoom`, `KEYCTX_INGAME`) in `content.blood` and wired live hold queries to `Input.keybind_down`. ([#1](https://github.com/MarrowMC/logicalzoom/pull/1))
- Bundled verbatim upstream `assets/logical_zoom/lang/en_us.json` (`key.logical_zoom.zoom` = `Toggle Zoom`, `key.category.logicalzoom.logical_zoom` = `Logical Zoom`), `icon.png`, and `logo.png` under the `logical_zoom` resource namespace, with full MIT attribution in `LICENSE-UPSTREAM` and `THIRD_PARTY_NOTICES.md`. ([`7702d4e`](https://github.com/MarrowMC/logicalzoom/commit/7702d4edce3b4c7729ec0331fc4cf8c6099dfd5f))
- Added `docs/cover.webp`, 9 unit/property/`SimHost`/zero-alloc tests in `tests.blood`, and 4 headless Minecraft `26.4.1` E2E scenarios (`01_zoom_parity_720p`, `02_fov90_720p`, `03_rebind_and_reload_720p`, `04_ultrawide_1440p`) with golden PNG snapshots in `tests/e2e/golden/`. ([#1](https://github.com/MarrowMC/logicalzoom/pull/1))

**Note:** Unofficial Marrow port of [LogicalGeekBoy/logical_zoom](https://github.com/LogicalGeekBoy/logical_zoom) `v0.0.37` (`MIT`), not made by, endorsed by, or affiliated with the upstream authors. Original mod by LogicalGeekBoy and upstream contributors (see `THIRD_PARTY_NOTICES.md`).

**Full Changelog**: https://github.com/MarrowMC/logicalzoom/commits/v0.0.1
