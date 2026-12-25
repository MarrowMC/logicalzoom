# Logical Zoom (Unofficial Marrow Port)

![Logical Zoom focused on a 3-bay target pavilion 26 blocks away](docs/cover.webp)

An **unofficial Marrow port** of
[LogicalGeekBoy/logical_zoom](https://github.com/LogicalGeekBoy/logical_zoom)
(`v0.0.37`, `MIT`), written in clean-room Blood for standalone vanilla
Minecraft `26.4.1`.

This project is not made by, endorsed by, or affiliated with LogicalGeekBoy,
the upstream contributors, or Mojang Studios.

## Requirements

- **Minecraft:** Java Edition `26.4.1` (standalone vanilla, no other mod loader)
- **Marrow:** `v0.3.8+` (post-`v0.3.7` runtime including `MarrowMC/marrow#611`,
  `SDK_SCHEMA_HASH = 0x0B4908A82CFC5FD9`)
- **Side:** Client-only (`caps: [.Render, .Input]`)

## Features (100% Upstream `v0.0.37` Parity)

- **Hold-to-zoom keybind:** `key.logical_zoom.zoom` (`Toggle Zoom`) under
  `Logical Zoom`, bound to `C` by default and rebindable in Options -> Controls
  -> Key Binds (persisted in `options.txt`). Never triggers while a GUI, chat,
  inventory, or pause screen is open.
- **Exact optical zoom:** Scales the world projection matrix in X and Y by
  `1 / 0.23` (`2 * atan(tan(fov / 2) / (1 / 0.23))`) relative to your live
  computed FOV (respecting `Options.fov`, sprint, speed, spyglass, and fluid
  modifiers) without zooming `hudFov` or the 2D HUD. For example, `70` deg zooms
  to `18.30` deg and `90` deg zooms to `25.91` deg.
- **Cinematic smooth camera:** Enables `Options.smoothCamera` when zoom starts
  and restores your exact prior `smoothCamera` state (`true` or `false`) when
  zoom ends.
- **Clean first-person view:** Hides first-person hands and held items while
  zooming in first-person, keeping `ScreenEffectRenderer` overlays (such as
  fire) and third-person (`F5`) rendering intact.
- **Zero-allocation & minimal permissions:** Requests only `.Render` and
  `.Input`, allocates zero heap bytes on `on_frame_begin` and `on_client_tick`,
  and adds no server requirement, commands, config files, or network packets.

See `PARITY.md` for the complete 16-surface parity audit (`14/14` done).

## Build and Test

```sh
marrow check . --strict-wiring
marrow test . --sdk <marrow-sdk-dir> --db <temp-db-dir>
marrow fuse --compile --release . -o logicalzoom.clot --mc 26.4.1 --sdk <marrow-sdk-dir> --db <temp-db-dir>
```

Headless Minecraft `26.4.1` E2E scenarios live in `tests/e2e/`
(`01_zoom_parity_720p.json`, `02_fov90_720p.json`,
`03_rebind_and_reload_720p.json`, and `04_ultrawide_1440p.json`) alongside
golden PNG snapshots in `tests/e2e/golden/`.

## License and Attribution

Licensed under `MIT` (see `LICENSE`). The verbatim upstream license is in
`LICENSE-UPSTREAM`, and full provenance, author credits, and asset audit notes
are in `THIRD_PARTY_NOTICES.md`.
