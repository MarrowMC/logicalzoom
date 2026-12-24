# Changelog

All notable changes to this unofficial Marrow port of Logical Zoom are recorded here.

## Unreleased

### Highlights

- Initial clean-room Blood port of Logical Zoom `v0.0.37` for standalone Minecraft `26.4.1` (untagged pending Marrow core camera and keybind primitives `GAP-LZ-01..GAP-LZ-05` in `PARITY.md`).

### Zoom Engine and Content

#### Improvements

- Added the zero-allocation zoom state machine and exact `v0.0.37` projection-matrix FOV math (`zoomLevel = 0.23`, `Options.smoothCamera` save/restore, screen-open and disconnect reset, and first-person hand-hiding predicate) in `zoom.blood`.
- Added declarative `MCNT` `TBL_KEYBIND` registration for `logical_zoom:zoom` (default `C`, category `key.category.logicalzoom.logical_zoom`, in-game context) in `content.blood`.
- Added boxed `marrow.StateLease<std.Box<LiveState>>` lifecycle hooks (`on_init`, `on_shutdown`, `on_client_tick`, `on_frame_begin`) in `lib.blood`, keeping live zoom cleanly inactive until core gaps land.
- Bundled verbatim upstream `assets/logical_zoom/lang/en_us.json` (2 keys), `icon.png`, and `logo.png` under the `logical_zoom` resource namespace, with full MIT attribution.
- Added unit, property, `MCNT`, `marrow.SimHost`, and `@budget(max_heap_allocs: 0)` tests in `tests.blood`, plus a headless `26.4.1` boot and localization smoke scenario in `tests/e2e/01_smoke_boot.json`.
