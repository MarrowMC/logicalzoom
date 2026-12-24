# Logical Zoom (Unofficial Marrow Port)

An **unofficial Marrow port** of
[LogicalGeekBoy/logical_zoom](https://github.com/LogicalGeekBoy/logical_zoom)
(`v0.0.37`, `MIT`), written in clean-room Blood for standalone vanilla
Minecraft `26.4.1`.

This project is not made by, endorsed by, or affiliated with LogicalGeekBoy,
the upstream contributors, or Mojang Studios.

## Status

**Pre-release (blocked on Marrow core SDK primitives; `v0.0.1` not yet tagged).**

- **Complete and tested:**
  - Declarative `MCNT` `TBL_KEYBIND` registration for `logical_zoom:zoom`
    (default `C`, GLFW `67`, `KEYCTX_INGAME`, category
    `key.category.logicalzoom.logical_zoom`) in `content.blood`.
  - Pure, zero-allocation zoom state machine and exact `v0.0.37` projection
    scaling math (`zoomLevel = 0.23`, `projectionMatrix.scale(1 / 0.23, 1 / 0.23, 1)`,
    equivalent vertical FOV `2 * atan(tan(fov / 2) / (1 / 0.23))`,
    `Options.smoothCamera` save/restore, screen-open suppression, and
    first-person hand-hiding predicate) in `zoom.blood`.
  - Boxed session-only `LiveState` lifecycle (`on_init`, `on_shutdown`,
    `on_client_tick`, `on_frame_begin`) in `lib.blood`.
  - Verbatim upstream `assets/logical_zoom/lang/en_us.json`, `icon.png`, and
    `logo.png` (preserving the exact upstream `logical_zoom` resource
    namespace).
- **Awaiting Marrow core (`GAP-LZ-01..GAP-LZ-05` in `PARITY.md`):**
  Live zoom stays inactive on Marrow `0.3.6` until Marrow core wires
  `Gpu.set_fov` into the `26.4.1` world projection (with unscaled FOV read and
  quarantine/disconnect reset), registers `TBL_KEYBIND` in `Options.keyMappings`
  with `Input.keybind_down`, exposes `Options.smoothCamera` override/restore,
  and exposes first-person hand hiding plus `CameraType`. No hardcoded `C`
  keycode, hardcoded `70` base FOV, or partial zoom workaround is used.

## Features (Upstream `v0.0.37` Parity)

- **Hold-to-zoom keybind:** `key.logical_zoom.zoom` (`Toggle Zoom`) under
  `Logical Zoom`, bound to `C` by default and rebindable in Options -> Controls
  -> Key Binds. Never triggers while a GUI, chat, or pause screen is open.
- **Exact optical zoom:** Scales the world projection matrix in X and Y by
  `1 / 0.23` relative to the live computed FOV (respecting `Options.fov`,
  sprint, speed, spyglass, and fluid modifiers) without zooming `hudFov`.
- **Cinematic smooth camera:** Enables `Options.smoothCamera` when zoom starts
  and restores the player's exact prior `smoothCamera` state when zoom ends.
- **Clean first-person view:** Hides first-person hands and held items while
  zooming in first-person, keeping screen effects and third-person rendering
  intact.
- **Client-only:** No server install, commands, config files, or network
  packets.

## Build and Test

```sh
marrow check . --strict-wiring
marrow test . --sdk <marrow-sdk-dir> --db <temp-db-dir>
marrow fuse --compile . -o logicalzoom.clot --mc 26.4.1 --sdk <marrow-sdk-dir> --db <temp-db-dir>
```

## License and Attribution

Licensed under `MIT` (see `LICENSE`). The verbatim upstream license is in
`LICENSE-UPSTREAM`, and full provenance, author credits, and asset audit notes
are in `THIRD_PARTY_NOTICES.md`.
