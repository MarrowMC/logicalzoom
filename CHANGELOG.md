# Changelog

All notable changes to this unofficial Marrow port of Logical Zoom are recorded here.

## Unreleased

### Highlights

- **Hold-to-Zoom Keybind**: Hold `C` (or rebind `Toggle Zoom` under `Logical Zoom` in Options -> Controls -> Key Binds) to zoom smoothly in-game without triggering inside chat, inventory, or pause screens.
- **Exact Optical Zoom**: Scales the world projection by `1 / 0.23` relative to your live FOV (including `Options.fov`, sprint, speed, spyglass, and fluid modifiers) while leaving the 2D HUD and viewmodel FOV unzoomed.
- **Cinematic Smooth Camera and Hidden Hand**: Enables `Options.smoothCamera` while zooming and restores your exact prior setting on release, and hides first-person hands and held items without hiding screen effects.

### Zoom Engine and Content

#### Improvements

- Added the zero-allocation zoom state machine and exact `v0.0.37` projection-matrix FOV math (`zoomLevel = 0.23`, `Options.smoothCamera` save/restore, screen-open and disconnect reset, and first-person hand-hiding predicate) in `zoom.blood`.
- Added declarative `MCNT` `TBL_KEYBIND` registration for `logical_zoom:zoom` (default `C`, category `key.category.logicalzoom.logical_zoom`, `KEYCTX_INGAME`) in `content.blood`.
- Wired `on_frame_begin`, `on_client_tick`, `on_init`, and `on_shutdown` in `lib.blood` to `Input.keybind_down`, `Gpu.camera_state`, `Gpu.set_fov`, `Gpu.set_smooth_camera_override`, and `Gpu.set_hand_hidden`, narrowing `marrow.blood` capabilities to `[.Render, .Input]`.
- Bundled verbatim upstream `assets/logical_zoom/lang/en_us.json` (2 keys), `icon.png`, and `logo.png` under the `logical_zoom` resource namespace, with full MIT attribution.
- Added 9 unit, property, `MCNT`, `marrow.SimHost`, multi-mod slot composition, and `@budget(max_heap_allocs: 0)` tests in `tests.blood`, plus 4 headless `26.4.1` E2E scenarios in `tests/e2e/` (`01_zoom_parity_720p`, `02_fov90_720p`, `03_rebind_and_reload_720p`, `04_ultrawide_1440p`).
- Untagged pending zero-ABI Marrow runtime fix `GAP-LZ-06` (`compute_active_caps` propagating `ABI_CAP_RENDER`).
