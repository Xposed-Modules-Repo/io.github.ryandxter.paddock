# Pad Dock Unlock

**English** | [中文](README.zh-CN.md) | [Bahasa Indonesia](README.id.md)

An LSPosed module that removes the **7-item limit** of the launcher dock on Xiaomi tablets, so you can pin as many apps to the dock as you like — no more overflow into the recents section.

![Icon](docs/icon.png)

## Why does this exist?

On HyperOS/MIUI tablets, the launcher dock (the "hotseats" bar pinned at the bottom of the home screen) accepts at most **7 pinned items**. Pin one more and it simply won't stick — extra apps only ever show up in the recents section of the dock.

Reverse-engineering the MiuiHome launcher on the target device shows this is not a layout constraint but a hard-coded number. `DeviceConfig.calculateHotseatMaxCount()` returns a fixed value per device type:

```
laptop mode -> 9
pad device  -> 7
foldable    -> 5
phone       -> derived from screen width
```

The dock's full-check is `HotSeatsList.isFull()`, which is just `itemCount >= DeviceConfig.getHotseatMaxCount()`. Once the count hits 7, `Launcher.addItemToHotseats()` refuses new pins.

This module forces `getHotseatMaxCount()` and `calculateHotseatMaxCount()` to return **99** inside `com.miui.home`, so the dock effectively accepts unlimited pins. Nothing else in the launcher is touched — the recents provider does not read this value, so the recents section behaves exactly as before.

## What you get

- Pin a 8th, 9th, 10th… app to the dock and it stays pinned.
- No fake UI, no replacement launcher — Xiaomi's own dock, with its own limit lifted.

## Tested on

- **Xiaomi Pad 6S Pro** (codename **sheng**), HyperOS 1.0 `V816.0.8.0.UNXIDXM`, Android 14
- MiuiHome `RELEASE-4.40.0.7224-07251344` (versionCode 440007224)
- LSPosed (also compatible with Vector, the maintained LSPosed fork — both use the classic Xposed API)

> ⚠️ The hooks target `com.miui.home.launcher.DeviceConfig` in the MiuiHome build above. A MiuiHome/HyperOS update may rename or restructure it and the module will silently stop working (it logs and never crashes the app). Reports for other devices/builds are welcome.

## Requirements

- A Xiaomi tablet running MIUI/HyperOS with the list-style dock
- Android 14 (minSdk 34 of this build)
- A working Xposed framework: LSPosed or Vector
- Scope: `com.miui.home` (pre-declared by the module)

## Installation

1. Download the APK from [Releases](../../releases).
2. Install it.
3. Open LSPosed/Vector Manager → Modules → enable **Pad Dock Unlock** (scope `com.miui.home` should be pre-selected).
4. Force stop MiuiHome (or restart the launcher) so the module loads.
5. Pin away — the dock no longer stops at 7.

## How it works

Two hooks on the same value, both verified against the decompiled code of the target MiuiHome build:

| Hook | Role | Effect |
| --- | --- | --- |
| `DeviceConfig.getHotseatMaxCount()` | Returns the cached static cap read by every consumer (`HotSeatsList.isFull()`, `HotSeatsScreenViewContent.isSeatsFull()`) | Cap reads as 99 |
| `DeviceConfig.calculateHotseatMaxCount()` | Computes the cap (hard-coded 7 for pads) whenever the launcher (re)calculates it | Cap is recomputed as 99 |

The module only raises the number and lets Xiaomi's own dock code do the rest.

## Building

No Gradle needed — the project builds with a plain shell script using the Android SDK command-line tools:

```bash
./build.sh
```

The script downloads the Xposed API jar (compile-only) if missing, compiles resources with `aapt2`, compiles and dexes the Java sources, then zipaligns and signs the APK with a locally generated keystore (`tools/release.keystore`, created on first run — keep it private, it is git-ignored).

## Changelog

- **1.0** — First release. SHA-256 of the release APK: `a754addef53679df2c709b3a60ca4efaca86831d9bab66e7daa3540ea93f50ca`

## License

MIT — see [LICENSE](LICENSE).

## Credits

Made by [rvmeur](https://github.com/ryandxter) after one too many encounters with a dock that decided seven apps were quite enough, thank you.
