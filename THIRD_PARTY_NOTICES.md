# Third-Party Notices

This repository is an **unofficial Marrow port** of **Logical Zoom**, written in
clean-room Blood for standalone vanilla Minecraft `26.4.1`. It is not made by,
endorsed by, or affiliated with LogicalGeekBoy, the upstream contributors, or
Mojang Studios.

## Upstream Project

- **Name:** Logical Zoom
- **Repository:** https://github.com/LogicalGeekBoy/logical_zoom
- **Homepage:** https://logicalgeekboy.com
- **Branch / Tag:** `master` / `v0.0.37`
- **Upstream version:** `0.0.37` (targeting Minecraft `>=26.3`)
- **Pinned commit SHA:** `718b8e9f86bba5915250f497bbb1487275485333` (2026-09-22)
- **License:** `MIT` (verbatim copy of upstream `LICENSE.md` in `LICENSE-UPSTREAM`)
- **License blob SHA:** `e71fca664d4186996170b4acb536e4dc94fd4bda`
- **Copyright holder:** `Copyright 2019 LogicalGeekBoy`
- **Upstream authors (from `src/main/resources/fabric.mod.json`):**
  LogicalGeekBoy, mraspberry, wifi-left, cythorg, BJTMastermind, 0xJoeMama,
  OpenBagTwo, Ruben, Fulgar, R00tB33rMan

## License and Asset Audit

A full recursive scan of all 18 tracked files in the pinned upstream tree found:

- One root `LICENSE.md` file (`MIT`, `Copyright 2019 LogicalGeekBoy`).
- Matching `"license": "MIT"` in `src/main/resources/fabric.mod.json`.
- Zero nested `LICENSE*`, `COPYING*`, `NOTICE*`, `THIRD_PARTY*`, or `CREDITS*`
  files.
- Zero sound files, zero fonts, zero block/item textures, and zero GUI sheets.
- Three static resource files under `src/main/resources/assets/logical_zoom/`,
  all copied verbatim under `assets/logical_zoom/` (preserving the exact
  upstream Minecraft resource namespace `logical_zoom`):
  - `assets/logical_zoom/lang/en_us.json` (blob SHA
    `7042d369baaa3e400c52be05fb407b0ec8a0ddef`): 2 translation keys
    (`key.logical_zoom.zoom`, `key.category.logicalzoom.logical_zoom`). This is
    the only localization file in upstream `v0.0.37`.
  - `assets/logical_zoom/icon.png` (blob SHA
    `3b70b62e4bd8b1a5c739df359dd99575ec02b232`, `128x128` RGBA, 15,312 bytes):
    visually inspected; original stylized cartoon/pixelated avatar illustration
    by LogicalGeekBoy, not derived from Mojang assets.
  - `assets/logical_zoom/logo.png` (blob SHA
    `ea9468673078b957503ebfa976b438dd3a25c087`, `400x400` RGBA, 98,829 bytes):
    visually inspected; full-size version of the same original illustration,
    not derived from Mojang assets.
- No upstream build scripts, Gradle wrapper binaries, git hooks, or Java
  sources were executed or copied into this repository.

## Exclusions

- `gradle/wrapper/gradle-wrapper.jar`, `gradle/wrapper/gradle-wrapper.properties`,
  `gradlew`, `gradlew.bat`, `build.gradle`, `gradle.properties`,
  `settings.gradle`, and `.github/workflows/gradle.yml`: **excluded** (Marrow
  compiles Blood directly).
- `src/main/resources/fabric.mod.json`,
  `src/main/resources/logical_zoom.client-mixins.json`, and
  `src/main/java/com/logicalgeekboy/logical_zoom/*.java`: **excluded** (Marrow
  is a standalone mod loader; all runtime code is written from scratch in
  Blood).
