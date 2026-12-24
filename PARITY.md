# Logical Zoom Parity Manifest

- **Marrow mod ID / repo:** `logicalzoom` (`https://github.com/MarrowMC/logicalzoom`)
- **Minecraft resource namespace:** `logical_zoom` (exact upstream namespace)
- **Upstream:** `LogicalGeekBoy/logical_zoom` (`https://github.com/LogicalGeekBoy/logical_zoom`)
- **Pinned upstream ref:** `master` / `v0.0.37` (`718b8e9f86bba5915250f497bbb1487275485333`, 2026-09-22, targeting MC `>=26.3`)
- **Upstream license:** `MIT` (`LICENSE.md` blob `e71fca664d4186996170b4acb536e4dc94fd4bda`)
- **Target Minecraft:** `26.4.1` (standalone vanilla, JDK 25 FFM)
- **Audited Marrow SDK:** `0.3.6` (snapshot `f2ab81b0`, `SDK_SCHEMA_HASH = 0x04393F27529464E3`)
- **Overall status:** `BLOCKED_ON_CORE` (`v0.0.1` not tagged; 8 `done`, 6 `blocked`, 0 `todo`, 0 stubs)

## Surface Summary (All 16 Playbook Surfaces)

| # | Surface | Upstream Count | Ported / Done | Blocked | Notes |
|---|---|---:|---:|---:|---|
| 1 | Blocks | 0 | 0 | 0 | Client-only utility mod |
| 2 | Items | 0 | 0 | 0 | None upstream |
| 3 | Creative tabs | 0 | 0 | 0 | None upstream |
| 4 | Recipes | 0 | 0 | 0 | None upstream |
| 5 | Data and worldgen | 0 | 0 | 0 | None upstream |
| 6 | Entities, effects, fluids, particles | 0 | 0 | 0 | None upstream |
| 7 | GUIs, HUDs, tooltips | 0 | 0 | 0 | Uses vanilla Controls -> Key Binds only |
| 8 | Keybinds | 1 | 1 (MCNT def) | 2 (host reg + query) | `key.logical_zoom.zoom`, default `C` |
| 9 | Commands | 0 | 0 | 0 | None upstream |
| 10 | Config | 0 | 0 | 0 | No config file, scroll-zoom, or toggle mode in `v0.0.37` |
| 11 | Networking | 0 | 0 | 0 | Pure client-side (`side: .Client`) |
| 12 | Visuals, camera, rendering | 3 behaviors + 2 icons | 2 icons + math/state | 3 (host wiring) | Projection scale, smooth camera, hide first-person hand |
| 13 | Audio | 0 | 0 | 0 | None upstream |
| 14 | Localization | 1 file (2 keys) | 1 file (2 keys) | 0 | `assets/logical_zoom/lang/en_us.json` |
| 15 | Cross-mod interop | 0 | 0 | 0 | No `PortBus` or `JEI` surfaces; composable camera note in `GAP-LZ-01` |
| 16 | Security, lifecycle, invariants | 3 | 2 | 1 (host quarantine/E2E) | Zero-alloc, fail-closed FOV math, clean reset on screen-open/shutdown/quarantine |

## Detailed Parity Rows

### 8. Keybinds

| ID | Upstream Item | Exact Upstream Behavior (`v0.0.37`) | Status | Notes |
|---|---|---|---|---|
| `KB-01` | `TBL_KEYBIND` declaration | `logical_zoom:zoom`, default `KEY_C` (GLFW `67` / SDL3 `6`), no modifiers, in-game context, category `logicalzoom:logical_zoom` (`key.category.logicalzoom.logical_zoom`) | `done` | `content.blood` `register_content`; verified in `MCNT` unit test and `marrow inspect`. |
| `KB-02` | Controls-screen registration & persistence | Registered via `KeyMappingHelper.registerKeyMapping` into `Options.keyMappings` as `key.logical_zoom.zoom` under `KeyMapping.Category.register(Identifier("logicalzoom", "logical_zoom"))`; rebindable (keyboard or mouse) and saved in `options.txt` | `blocked:GAP-LZ-02` | `McntDefs.java` does not decode `TBL_KEYBIND` and `mc264` does not register mod `KeyMapping`s or map GLFW `67` -> SDL3 `InputConstants.KEY_C` (`6`). |
| `KB-03` | Hold-to-zoom query & screen suppression | `LogicalZoom.isZooming()` returns `keyBinding.isDown()` (released automatically when any screen opens; never triggers in chat, inventory, or pause) | `blocked:GAP-LZ-02` | Pure suppression logic is `done` in `zoom.blood` + `Ui.gui_screen_open()`; `marrow.Input` lacks `keybind_down(id_hash)`. No hardcoded `C` fallback is used. |

### 12. Visuals, Camera, and Rendering

| ID | Upstream Item | Exact Upstream Behavior (`v0.0.37`) | Status | Notes |
|---|---|---|---|---|
| `CAM-01` | Zoom factor & projection math | `zoomLevel = (float) 0.23`; `projectionMatrix.scale(1.0f / 0.23f, 1.0f / 0.23f, 1.0f)` in `GameRenderer.renderLevel` (equivalent to `fov_eff = 2 * atan(tan(fov / 2) / (1 / 0.23))`, preserving `Options.fov`, sprint, speed, spyglass, and fluid modifiers; `hudFov` untouched) | `done` | Pure zero-alloc math in `zoom.blood` (`projection_scale`, `zoomed_fov_deg`, `linear_fov_scale_for`), verified for `1..=179` deg. |
| `CAM-02` | Live world projection scaling | Applies zoom to the rendered `26.4.1` world projection matrix with zero 1-frame lag, leaves `render3dHud` (`hudFov`) unzoomed, and restores exact prior FOV on release/screen-open/disconnect/shutdown | `blocked:GAP-LZ-01` | `Gpu.set_fov` writes `RenderFrameSync.fovScale`, which has zero callers in `mc264` for vanilla `Camera` / `GameRenderer.renderLevel`; unscaled `HF_FOV_DEG` is also not exposed to mods. |
| `CAM-03` | Smooth camera state machine | `manageSmoothCamera()` saves `originalSmoothCameraEnabled = mc.options.smoothCamera` on zoom start, enables `smoothCamera = true`, and restores exact prior value (`true` or `false`) on zoom stop | `done` | Pure zero-alloc `zoom_step` and `zoom_reset` in `zoom.blood`, verified with unit and 2,000-step randomized property tests. |
| `CAM-04` | Live `Options.smoothCamera` control | Enables vanilla cinematic mouse smoothing (`MouseHandler.turnPlayer` via `Options.smoothCamera`) while zooming and restores exact prior value on release/screen-open/disconnect/shutdown | `blocked:GAP-LZ-03` | No SDK opcode reads or overrides `Options.smoothCamera`. Upstream does not alter `Options.sensitivity()`. |
| `CAM-05` | Hide first-person hands & items | `LogicalZoomMixin.logicalZoom$hideHandsWhenZooming` skips `FirstPersonHandsAndItemsRenderer.submitHandsWithItems` in `GameRenderer.renderItemInHand` when `isZooming() && options.getCameraType().isFirstPerson()` (leaving `ScreenEffectRenderer` intact) | `blocked:GAP-LZ-04` | `should_hide_first_person_hand` is `done` in `zoom.blood`; no SDK opcode hides first-person hands or reads `CameraType`. |
| `AST-01` | `assets/logical_zoom/icon.png` | `128x128` RGBA mod icon (original MIT art, non-Mojang) | `done` | Copied verbatim (`3b70b62e4bd8b1a5c739df359dd99575ec02b232`). |
| `AST-02` | `assets/logical_zoom/logo.png` | `400x400` RGBA mod logo (original MIT art, non-Mojang) | `done` | Copied verbatim (`ea9468673078b957503ebfa976b438dd3a25c087`). |

### 14. Localization

| ID | Upstream Item | Exact Upstream Behavior (`v0.0.37`) | Status | Notes |
|---|---|---|---|---|
| `LOC-01` | `assets/logical_zoom/lang/en_us.json` | `"key.logical_zoom.zoom": "Toggle Zoom"` and `"key.category.logicalzoom.logical_zoom": "Logical Zoom"` (only lang file upstream) | `done` | Copied verbatim (`7042d369baaa3e400c52be05fb407b0ec8a0ddef`); verified in live headless MC `26.4.1` via `tellraw` translation check. |

### 16. Security, Lifecycle, and Invariants

| ID | Invariant | Requirement | Status | Notes |
|---|---|---|---|---|
| `INV-01` | Fail-closed math & zero-alloc hot path | `NaN`, `Inf`, `<= 0`, and `>= 180` FOV inputs never produce `NaN`/`Inf` scales; `zoom_step`, `zoom_reset`, `apply_zoom_frame`, and FOV math allocate 0 heap bytes | `done` | Guarded with `@budget(max_heap_allocs: 0)` and tested in `tests.blood`. |
| `INV-02` | Session-only boxed state & clean shutdown | State lives in `marrow.StateLease<std.Box<LiveState>>`; never persisted; `on_shutdown` and screen-open clear active zoom and reset FOV to `1.0` | `done` | Verified on `marrow.SimHost` in `tests.blood`. |
| `INV-03` | Quarantine/disconnect reset & E2E telemetry | Mod trap/quarantine/disable/unload/disconnect resets `fov_scale`, `smoothCamera`, and `hand_hidden`; headless agent driver reports `smooth_camera`, `fov_option`, `camera_fov_deg`, `fov_scale`, `hand_hidden`, and `camera_type` | `blocked:GAP-LZ-01,GAP-LZ-05` | `HostBridge.out_fov_scale` is currently sticky across quarantine/disconnect; `Mc264AgentDriver.publishClientState` omits camera/smooth-camera fields. |

## Core Gaps Blocking `v0.0.1`

1. **`GAP-LZ-01`:** Wire `Gpu.set_fov` (`OP_GPU_SET_FOV`) to the live MC `26.4.1` world projection in `mc264`, expose unscaled `Camera.getFov()` (or specify tangent-space projection scaling explicitly), reject invalid `scale` without corrupting `out_fov_scale`, and reset/compose per mod slot on frame/quarantine/disable/unload/disconnect.
2. **`GAP-LZ-02`:** Decode `MCNT` `TBL_KEYBIND` in `McntDefs.java`, register `KeyMapping`s in `Options.keyMappings` (converting GLFW keycodes via `InputDpiNormalizer.glfwToSdlScancode`, caching `KeyMapping.Category` by `Identifier`, and preserving `options.txt` bindings), and add `Input.keybind_down` / `Input.keybind_just_pressed` (shared with `GAP-TOP-09`).
3. **`GAP-LZ-03`:** Expose `Options.smoothCamera` read and per-slot save/restore override (auto-restored on release, quarantine, disable, unload, disconnect, and shutdown).
4. **`GAP-LZ-04`:** Expose first-person hand hiding (`Hook.headVeto` on `GameRenderer.renderItemInHand`) and `Options.getCameraType()` read via `Gpu`.
5. **`GAP-LZ-05`:** Add read-only `smooth_camera`, `fov_option`, `camera_fov_deg`, `fov_scale`, `hand_hidden`, and `camera_type` fields to `Mc264AgentDriver.publishClientState` for deterministic headless E2E assertions.
