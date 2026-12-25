# Logical Zoom Parity Manifest

- **Marrow mod ID / repo:** `logicalzoom` (`https://github.com/MarrowMC/logicalzoom`)
- **Minecraft resource namespace:** `logical_zoom` (exact upstream namespace)
- **Upstream:** `LogicalGeekBoy/logical_zoom` (`https://github.com/LogicalGeekBoy/logical_zoom`)
- **Pinned upstream ref:** `master` / `v0.0.37` (`718b8e9f86bba5915250f497bbb1487275485333`, 2026-09-22, targeting MC `>=26.3`)
- **Upstream license:** `MIT` (`LICENSE.md` blob `e71fca664d4186996170b4acb536e4dc94fd4bda`)
- **Target Minecraft:** `26.4.1` (standalone vanilla, JDK 25 FFM)
- **Verified Marrow runtime:** `snap-42f2c509` (`marrow 0.3.7` + `MarrowMC/marrow#611`, `SDK_SCHEMA_HASH = 0x0B4908A82CFC5FD9`, `ABI_SCHEMA_HASH = 0x85489C13272F9C82`; requires Marrow `v0.3.8+` for `#611`)
- **Overall status:** `SHIPPED` (`100%` parity: 14 `done`, 0 `blocked`, 0 `todo`, 0 stubs)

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
| 12 | Visuals, camera, rendering | 3 behaviors + 2 icons | 7 rows | 0 | Projection scale, smooth camera, hide first-person hand, icons |
| 13 | Audio | 0 | 0 | 0 | None upstream |
| 14 | Localization | 1 file (2 keys) | 1 file (2 keys) | 0 | `assets/logical_zoom/lang/en_us.json` |
| 15 | Cross-mod interop | 0 | 0 | 0 | Per-slot camera composition verified in `SimHost` |
| 16 | Security, lifecycle, invariants | 3 | 3 rows | 0 | Zero-alloc, fail-closed FOV math, clean reset, 647/647 live E2E |

## Detailed Parity Rows

### 8. Keybinds

| ID | Upstream Item | Exact Upstream Behavior (`v0.0.37`) | Status | Notes |
|---|---|---|---|---|
| `KB-01` | `TBL_KEYBIND` declaration | `logical_zoom:zoom`, default `KEY_C` (GLFW `67` / SDL3 `6`), no modifiers, in-game context, category `logicalzoom:logical_zoom` (`key.category.logicalzoom.logical_zoom`) | `done` | `content.blood` `register_content`; verified in `MCNT` unit test and `marrow inspect` (`mcnt: 1`). |
| `KB-02` | Controls-screen registration & persistence | Registered into `Options.keyMappings` before `Options.load()` as `key.logical_zoom.zoom` under `KeyMapping.Category` `logicalzoom:logical_zoom`; rebindable and saved in `options.txt` | `done` | Verified live in `03_rebind_and_reload_720p` (`183/183`, `relaunch=true`): `Logical Zoom` / `Toggle Zoom` `[C]` -> `[Z]`, persisted `key_key.logical_zoom.zoom:key.keyboard.z` in `options.txt` across save, clean quit `0`, and relaunch. |
| `KB-03` | Hold-to-zoom query & screen suppression | `LogicalZoom.isZooming()` returns `keyBinding.isDown()` (released automatically when any screen opens; never triggers in chat, inventory, or pause) | `done` | Wired to `Input.keybind_down(zoom_key_hash)` (`KEYCTX_INGAME`) with minimal `caps: [.Render, .Input]`. Verified live on `ChatScreen` (both opening while held and pressing while open), `InventoryScreen`, and `PauseScreen` at `720p` and `1440p`. |

### 12. Visuals, Camera, and Rendering

| ID | Upstream Item | Exact Upstream Behavior (`v0.0.37`) | Status | Notes |
|---|---|---|---|---|
| `CAM-01` | Zoom factor & projection math | `zoomLevel = (float) 0.23`; `projectionMatrix.scale(1.0f / 0.23f, 1.0f / 0.23f, 1.0f)` in `GameRenderer.renderLevel` (equivalent to `fov_eff = 2 * atan(tan(fov / 2) / (1 / 0.23))`, preserving `Options.fov`, sprint, speed, spyglass, and fluid modifiers; `hudFov` untouched) | `done` | Pure zero-alloc math in `zoom.blood`, verified for `1..=179` deg and matched against `marrow.fov_scale_for_tangent` (`< 1e-6` for `5..=179` deg). |
| `CAM-02` | Live world projection scaling | Applies zoom to the rendered `26.4.1` world projection matrix with zero 1-frame lag, leaves `render3dHud` (`hudFov`) and 2D HUD unzoomed, and restores exact prior FOV on release/screen-open/disconnect/shutdown | `done` | Verified live on `snap-42f2c509`: `FOV 70` -> `18.2976` deg (`0.261394`), `FOV 90` -> `25.9055` deg (`0.287839`), `Speed II` `84.0` -> `23.4003` deg (`0.278575`), sprint `80.5` -> `22.0363` deg (`0.273743`), and exact restore (`0.0198%` MAE on center pavilion crop). |
| `CAM-03` | Smooth camera state machine | `manageSmoothCamera()` saves `originalSmoothCameraEnabled = mc.options.smoothCamera` on zoom start, enables `smoothCamera = true`, and restores exact prior value (`true` or `false`) on zoom stop | `done` | Pure zero-alloc `zoom_step`, `zoom_reset`, and `smooth_camera_override_mode` in `zoom.blood`, verified with unit and 2,000-step randomized property tests. |
| `CAM-04` | Live `Options.smoothCamera` control | Enables vanilla cinematic mouse smoothing (`MouseHandler.turnPlayer` via `Options.smoothCamera`) while zooming and restores exact prior value on release/screen-open/disconnect/shutdown | `done` | Wired to `Gpu.set_smooth_camera_override(SMOOTH_CAMERA_FORCE_ON / INHERIT)`. Verified live for `false -> true -> false`, `true -> true -> true` (via `key.smoothCamera`, `CAMERA_FLAG_USER_SMOOTH` preserved), and smooth relative-mouse panning in `logicalzoom-demo.webm`. |
| `CAM-05` | Hide first-person hands & items | `LogicalZoomMixin.logicalZoom$hideHandsWhenZooming` skips `FirstPersonHandsAndItemsRenderer.submitHandsWithItems` in `GameRenderer.renderItemInHand` when `isZooming() && options.getCameraType().isFirstPerson()` (leaving `ScreenEffectRenderer` intact) | `done` | Verified live: held `diamond_sword` and hand hide in `FIRST_PERSON` (`hand_hidden == true`), `hand_hidden` clears in `THIRD_PERSON_BACK` (`ct=1`) and `THIRD_PERSON_FRONT` (`ct=2`) on `F5`, and vanilla fire overlay (`ScreenEffectRenderer`) remains visible while zoomed (`09_zoomed_fire_overlay_720p.png`). |
| `AST-01` | `assets/logical_zoom/icon.png` | `128x128` RGBA mod icon (original MIT art, non-Mojang) | `done` | Copied verbatim (`3b70b62e4bd8b1a5c739df359dd99575ec02b232`). |
| `AST-02` | `assets/logical_zoom/logo.png` | `400x400` RGBA mod logo (original MIT art, non-Mojang) | `done` | Copied verbatim (`ea9468673078b957503ebfa976b438dd3a25c087`). |

### 14. Localization

| ID | Upstream Item | Exact Upstream Behavior (`v0.0.37`) | Status | Notes |
|---|---|---|---|---|
| `LOC-01` | `assets/logical_zoom/lang/en_us.json` | `"key.logical_zoom.zoom": "Toggle Zoom"` and `"key.category.logicalzoom.logical_zoom": "Logical Zoom"` (only lang file upstream) | `done` | Copied verbatim (`7042d369baaa3e400c52be05fb407b0ec8a0ddef`); verified live in `tellraw` (`LZ_LANG: Logical Zoom / Toggle Zoom`) and vanilla `KeyBindsScreen`. |

### 16. Security, Lifecycle, and Invariants

| ID | Invariant | Requirement | Status | Notes |
|---|---|---|---|---|
| `INV-01` | Fail-closed math & zero-alloc hot path | `NaN`, `Inf`, `<= 0`, and `>= 180` FOV inputs never produce `NaN`/`Inf` scales; `zoom_step`, `zoom_reset`, `apply_zoom_frame`, `on_frame_begin`, and `on_client_tick` allocate 0 heap bytes | `done` | Guarded with `@budget(max_heap_allocs: 0)` and verified in `tests.blood` (`9/9` passing). |
| `INV-02` | Session-only boxed state & clean shutdown | State lives in `marrow.StateLease<std.Box<LiveState>>`; never persisted; `on_shutdown`, `on_client_tick`, and disconnect clear FOV, smooth camera, and hand-hidden overrides; composes with other mod slots | `done` | Verified on `marrow.SimHost` including host-reset self-healing, multi-mod slot composition, and simulated quarantine clear. |
| `INV-03` | Quarantine/disconnect reset & full live E2E | Mod trap/quarantine/disable/unload/disconnect resets `fov_scale`, `smoothCamera`, and `hand_hidden`; full `1280x720` + `3440x1440` E2E (`01..04`) and gameplay video pass on `logicalzoom.clot` | `done` | `647/647` live checks passed across `01_zoom_parity_720p` (`258/258`), `02_fov90_720p` (`99/99`), `03_rebind_and_reload_720p` (`183/183`, `relaunch=true`), and `04_ultrawide_1440p` (`107/107`), `0` traps, `0` quarantined, `strict_logs` clean, exit `0`, plus 26s gameplay video (`370` frames, exit `0`). |

## Resolved Core Dependencies

- `MarrowMC/marrow#435`: `TBL_KEYBIND` decoding and `Options.keyMappings` registration before `Options.load()` (with GLFW to SDL3 scancode mapping and `KeyMapping.Category` caching).
- `MarrowMC/marrow#441`: Live `Gpu.set_fov` projection scaling, `Gpu.camera_state`, `Gpu.set_smooth_camera_override`, `Gpu.set_hand_hidden`, per-slot reset on quarantine/disconnect/shutdown, and `Mc264AgentDriver` camera telemetry.
- `MarrowMC/marrow#496`: `Input.keybind_down` (`KEYCTX_INGAME` gating) and `client.screen_widgets`.
- `MarrowMC/marrow#611` (`a7483680d`): Propagated `SVC_BIT_GPU` / `manifest.CAP_RENDER` to `wire.ABI_CAP_RENDER` in `compute_active_caps` so `MGM1_OP_CAMERA_STATE` publishes live (verified: `opt=70`, `hud=70`, `flags=36/37/39/53`, `camera_type=0/1/2`).
