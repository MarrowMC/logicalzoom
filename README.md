# Logical Zoom (Unofficial Marrow Port)

An **unofficial Marrow port** of
[LogicalGeekBoy/logical_zoom](https://github.com/LogicalGeekBoy/logical_zoom)
(`v0.0.37`, `MIT`), written in clean-room Blood for standalone vanilla
Minecraft `26.4.1`.

This project is not made by, endorsed by, or affiliated with LogicalGeekBoy,
the upstream contributors, or Mojang Studios.

## Status

**Pre-release (all mod wiring complete; awaiting one zero-ABI Marrow runtime fix `GAP-LZ-06`; `v0.0.1` not yet tagged).**

- **Complete in this repository:**
  - Minimal client-only capabilities: `caps: [.Render, .Input]` (no `.Hud`,
    `.Save`, or `.Net`).
  - Declarative `MCNT` `TBL_KEYBIND` registration for `logical_zoom:zoom`
    (`key.logical_zoom.zoom`, default `C`, GLFW `67`, `KEYCTX_INGAME`, category
    `key.category.logicalzoom.logical_zoom`) in `content.blood`.
  - Pure, zero-allocation zoom state machine and exact `v0.0.37` projection
    scaling math (`zoomLevel = 0.23`, `projectionMatrix.scale(1 / 0.23, 1 / 0.23, 1)`,
    equivalent vertical FOV `2 * atan(tan(fov / 2) / (1 / 0.23))`,
    `Options.smoothCamera` save/restore, screen-open suppression, and
    first-person hand-hiding predicate) in `zoom.blood`.
  - Live `on_frame_begin`, `on_client_tick`, `on_init`, and `on_shutdown`
    wiring in `lib.blood` using `Input.keybind_down`, `Gpu.camera_state`,
    `Gpu.set_fov`, `Gpu.set_smooth_camera_override`, and `Gpu.set_hand_hidden`,
    all guarded with `@budget(max_heap_allocs: 0)` and boxed behind
    `marrow.StateLease<std.Box<LiveState>>`.
  - Verbatim upstream `assets/logical_zoom/lang/en_us.json`, `icon.png`, and
    `logo.png` under the `logical_zoom` resource namespace.
  - Four deterministic headless E2E scenarios in `tests/e2e/` (`720p` parity,
    `FOV 90`, Controls-screen rebind + reload, and `3440x1440` ultrawide).
- **Awaiting Marrow core (`GAP-LZ-06` in `PARITY.md`):**
  In Marrow `0bf3194f` (`v0.3.7`), `compute_active_caps` in
  `packages/runtime/state.blood` omits `SVC_BIT_GPU` / `manifest.CAP_RENDER` ->
  `wire.ABI_CAP_RENDER`, so `HostCoreRuntime.isRenderCapActive()` stays `false`
  and `Gpu.camera_state()` never receives `MGM1_OP_CAMERA_STATE` (`flags = 0`,
  `camera_type = 0`). Once that zero-ABI fix lands, the full `01..04` E2E and
  video gate will run and `v0.0.1` will be tagged.

## Features (Upstream `v0.0.37` Parity)

- **Hold-to-zoom keybind:** `key.logical_zoom.zoom` (`Toggle Zoom`) under
  `Logical Zoom`, bound to `C` by default and rebindable in Options -> Controls
  -> Key Binds (persisted in `options.txt`). Never triggers while a GUI, chat,
  or pause screen is open.
- **Exact optical zoom:** Scales the world projection matrix in X and Y by
  `1 / 0.23` relative to the live computed FOV (respecting `Options.fov`,
  sprint, speed, spyglass, and fluid modifiers) without zooming `hudFov` or the
  2D HUD.
- **Cinematic smooth camera:** Enables `Options.smoothCamera` when zoom starts
  and restores the player's exact prior `smoothCamera` state (`true` or
  `false`) when zoom ends.
- **Clean first-person view:** Hides first-person hands and held items while
  zooming in first-person, keeping `ScreenEffectRenderer` overlays and
  third-person rendering intact.
- **Client-only:** No server install, commands, config files, or network
  packets.

## Build and Test

```sh
marrow check . --strict-wiring
marrow test . --sdk <marrow-sdk-dir> --db <temp-db-dir>
marrow fuse --compile --release . -o logicalzoom.clot --mc 26.4.1 --sdk <marrow-sdk-dir> --db <temp-db-dir>
```

## License and Attribution

Licensed under `MIT` (see `LICENSE`). The verbatim upstream license is in
`LICENSE-UPSTREAM`, and full provenance, author credits, and asset audit notes
are in `THIRD_PARTY_NOTICES.md`.
