# Logical Zoom Parity Manifest

- **Marrow mod ID / repo:** `logicalzoom` (`https://github.com/MarrowMC/logicalzoom`)
- **Minecraft resource namespace:** `logical_zoom` (exact upstream namespace)
- **Upstream:** `LogicalGeekBoy/logical_zoom` (`https://github.com/LogicalGeekBoy/logical_zoom`)
- **Pinned upstream ref:** `master` / `v0.0.37` (`718b8e9f86bba5915250f497bbb1487275485333`, 2026-09-22, targeting MC `>=26.3`)
- **Upstream license:** `MIT` (`LICENSE.md` blob `e71fca664d4186996170b4acb536e4dc94fd4bda`)
- **Target Minecraft:** `26.4.1` (standalone vanilla, JDK 25 FFM)
- **Audited Marrow SDK:** `v0.3.7` ABI (snapshot `0bf3194f`, `SDK_SCHEMA_HASH = 0x0FDF12AB58B9DC26`)
- **Overall status:** `BLOCKED_ON_CORE` (`v0.0.1` not tagged; 11 `done`, 3 `blocked`, 0 `todo`, 0 stubs; all mod-side Blood wiring complete, awaiting zero-ABI `GAP-LZ-06` in Marrow runtime)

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
| 8 | Keybinds | 1 | 3 rows | 0 | `key.logical_zoom.zoom`, default `C`, rebind + reload verified |
| 9 | Commands | 0 | 0 | 0 | None upstream |
| 10 | Config | 0 | 0 | 0 | No config file, scroll-zoom, or toggle mode in `v0.0.37` |
| 11 | Networking | 0 | 0 | 0 | Pure client-side (`side: .Client`, `caps: [.Render, .Input]`) |
| 12 | Visuals, camera, rendering | 3 behaviors + 2 icons | 5 rows | 2 rows (`GAP-LZ-06`) | Mod wiring complete; `Gpu.camera_state()` lacks `ABI_CAP_RENDER` |
| 13 | Audio | 0 | 0 | 0 | None upstream |
| 14 | Localization | 1 file (2 keys) | 1 file (2 keys) | 0 | `assets/logical_zoom/lang/en_us.json` |
| 15 | Cross-mod interop | 0 | 0 | 0 | Per-slot camera composition verified in `SimHost` |
| 16 | Security, lifecycle, invariants | 3 | 2 rows | 1 row (`GAP-LZ-06`) | Zero-alloc, fail-closed FOV math, clean reset on screen-open/shutdown/quarantine |

## Detailed Parity Rows

### 8. Keybinds

| ID | Upstream Item | Exact Upstream Behavior (`v0.0.37`) | Status | Notes |
|---|---|---|---|---|
| `KB-01` | `TBL_KEYBIND` declaration | `logical_zoom:zoom`, default `KEY_C` (GLFW `67` / SDL3 `6`), no modifiers, in-game context, category `logicalzoom:logical_zoom` (`key.category.logicalzoom.logical_zoom`) | `done` | `content.blood` `register_content`; verified in `MCNT` unit test and `marrow inspect`. |
| `KB-02` | Controls-screen registration & persistence | Registered into `Options.keyMappings` before `Options.load()` as `key.logical_zoom.zoom` under `KeyMapping.Category` `logicalzoom:logical_zoom`; rebindable and saved in `options.txt` | `done` | Resolved by Marrow #435 / #496. Verified live: `Logical Zoom` / `Toggle Zoom` `[C]` in `KeyBindsScreen`, rebound `C -> Z`, persisted in `options.txt` across clean quit `0` and relaunch. |
| `KB-03` | Hold-to-zoom query & screen suppression | `LogicalZoom.isZooming()` returns `keyBinding.isDown()` (released automatically when any screen opens; never triggers in chat, inventory, or pause) | `done` | Wired to `Input.keybind_down(zoom_key_hash)` (`KEYCTX_INGAME`, Marrow #496) with minimal `caps: [.Render, .Input]`. Verified live on `ChatScreen` and `PauseScreen` (`kb=false` while raw `C` stays held). |

### 12. Visuals, Camera, and Rendering

| ID | Upstream Item | Exact Upstream Behavior (`v0.0.37`) | Status | Notes |
|---|---|---|---|---|
| `CAM-01` | Zoom factor & projection math | `zoomLevel = (float) 0.23`; `projectionMatrix.scale(1.0f / 0.23f, 1.0f / 0.23f, 1.0f)` in `GameRenderer.renderLevel` (equivalent to `fov_eff = 2 * atan(tan(fov / 2) / (1 / 0.23))`, preserving `Options.fov`, sprint, speed, spyglass, and fluid modifiers; `hudFov` untouched) | `done` | Pure zero-alloc math in `zoom.blood`, verified for `1..=179` deg and matched against `marrow.fov_scale_for_tangent` (`< 1e-6` for `5..=179` deg). |
| `CAM-02` | Live world projection scaling | Applies zoom to the rendered `26.4.1` world projection matrix with zero 1-frame lag, leaves `render3dHud` (`hudFov`) unzoomed, and restores exact prior FOV on release/screen-open/disconnect/shutdown | `blocked:GAP-LZ-06` | Wired to `Gpu.camera_state()` + `Gpu.set_fov()` (Marrow #441). `Gpu.set_fov` works live, but `compute_active_caps` omits `ABI_CAP_RENDER`, so `Mc264CameraOps.syncBeforeHooks` never publishes `MGM1_OP_CAMERA_STATE` (`flags == 0`, so `IN_WORLD`/`INITIALIZED`/`PANORAMIC` are never set). |
| `CAM-03` | Smooth camera state machine | `manageSmoothCamera()` saves `originalSmoothCameraEnabled = mc.options.smoothCamera` on zoom start, enables `smoothCamera = true`, and restores exact prior value (`true` or `false`) on zoom stop | `done` | Pure zero-alloc `zoom_step`, `zoom_reset`, and `smooth_camera_override_mode` in `zoom.blood`, verified with unit and 2,000-step randomized property tests. |
| `CAM-04` | Live `Options.smoothCamera` control | Enables vanilla cinematic mouse smoothing (`MouseHandler.turnPlayer` via `Options.smoothCamera`) while zooming and restores exact prior value on release/screen-open/disconnect/shutdown | `done` | Wired to `Gpu.set_smooth_camera_override(SMOOTH_CAMERA_FORCE_ON / INHERIT)` (Marrow #441). Verified in `SimHost` and live probe for both `false -> true -> false`, `true -> true -> true`, and smooth relative mouse pan; full `logicalzoom.clot` E2E re-runs once `GAP-LZ-06` lands. |
| `CAM-05` | Hide first-person hands & items | `LogicalZoomMixin.logicalZoom$hideHandsWhenZooming` skips `FirstPersonHandsAndItemsRenderer.submitHandsWithItems` in `GameRenderer.renderItemInHand` when `isZooming() && options.getCameraType().isFirstPerson()` (leaving `ScreenEffectRenderer` intact) | `blocked:GAP-LZ-06` | Wired to `Gpu.set_hand_hidden(out.hide_hand)` gated on `cam.camera_type == CAMERA_TYPE_FIRST_PERSON`. Hand hiding works live in first-person, but `cam.camera_type` stays `0` in `F5` third-person until `GAP-LZ-06` enables `MGM1_OP_CAMERA_STATE`. |
| `AST-01` | `assets/logical_zoom/icon.png` | `128x128` RGBA mod icon (original MIT art, non-Mojang) | `done` | Copied verbatim (`3b70b62e4bd8b1a5c739df359dd99575ec02b232`). |
| `AST-02` | `assets/logical_zoom/logo.png` | `400x400` RGBA mod logo (original MIT art, non-Mojang) | `done` | Copied verbatim (`ea9468673078b957503ebfa976b438dd3a25c087`). |

### 14. Localization

| ID | Upstream Item | Exact Upstream Behavior (`v0.0.37`) | Status | Notes |
|---|---|---|---|---|
| `LOC-01` | `assets/logical_zoom/lang/en_us.json` | `"key.logical_zoom.zoom": "Toggle Zoom"` and `"key.category.logicalzoom.logical_zoom": "Logical Zoom"` (only lang file upstream) | `done` | Copied verbatim (`7042d369baaa3e400c52be05fb407b0ec8a0ddef`); verified live in `tellraw` and vanilla `KeyBindsScreen`. |

### 16. Security, Lifecycle, and Invariants

| ID | Invariant | Requirement | Status | Notes |
|---|---|---|---|---|
| `INV-01` | Fail-closed math & zero-alloc hot path | `NaN`, `Inf`, `<= 0`, and `>= 180` FOV inputs never produce `NaN`/`Inf` scales; `zoom_step`, `zoom_reset`, `apply_zoom_frame`, `on_frame_begin`, and `on_client_tick` allocate 0 heap bytes | `done` | Guarded with `@budget(max_heap_allocs: 0)` and verified in `tests.blood` (`9/9` passing). |
| `INV-02` | Session-only boxed state & clean shutdown | State lives in `marrow.StateLease<std.Box<LiveState>>`; never persisted; `on_shutdown`, `on_client_tick`, and disconnect clear FOV, smooth camera, and hand-hidden overrides; composes with other mod slots | `done` | Verified on `marrow.SimHost` including multi-mod slot composition and simulated quarantine clear. |
| `INV-03` | Quarantine/disconnect reset & full live E2E | Mod trap/quarantine/disable/unload/disconnect resets `fov_scale`, `smoothCamera`, and `hand_hidden`; full `1280x720` + `3440x1440` E2E (`01..04`) and gameplay video pass on `logicalzoom.clot` | `blocked:GAP-LZ-06` | Host `Mc264CameraOps.reset` and `publishClientState` telemetry landed in #441; Blood-side `in_world: true -> false` clear and full `01..04` E2E runs await `GAP-LZ-06`. |

## Resolved and Remaining Core Gaps

- **Resolved (`GAP-LZ-01..05`):** Merged in Marrow #435 (`TBL_KEYBIND` registration), #441 (`Gpu.set_fov`, `camera_state`, `set_smooth_camera_override`, `set_hand_hidden`, E2E telemetry), and #496 (`Input.keybind_down`, `client.screen_widgets`).
- **Open (`GAP-LZ-06`, zero-ABI):** `compute_active_caps` in `packages/runtime/state.blood` omits `abi_vtable.SVC_BIT_GPU` / `manifest.CAP_RENDER` -> `wire.ABI_CAP_RENDER`, so `HostCoreRuntime.isRenderCapActive()` always returns `false` and `Mc264CameraOps.syncBeforeHooks` never publishes `MGM1_OP_CAMERA_STATE` (`Gpu.camera_state()` returns `flags = 0`, `camera_type = 0`, `option_fov_deg = 0`, `hud_fov_deg = 0`).
