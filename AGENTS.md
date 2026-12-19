# ClearWatch

Smart wearable (HarmonyOS watch) utility with three pages behind a menu: a Dashboard that reads process and system CPU usage, system memory (total, free, available) and graphics memory through `hidebug`; a Graph page that plots the same values as a VChart bar chart; and a Cache Cleaner that lists and deletes files in the app's own `cacheDir` matching `.tmp`, `.cache`, `.log`, `.bak` or cache/temp-like names. It only sees its own process and sandbox, not other apps. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with `routerMap` (`resources/base/profile/router_map.json`) |
| SDK | `compatibleSdkVersion` 5.1.0(18), no `targetSdkVersion` (`build-profile.json5`) |
| Kits | Performance Analysis Kit (`hidebug`), Core File Kit (`fileIo.listFile`, `rmdir`), Ability Kit, ArkUI, Basic Services Kit |
| Third-party packages | `@visactor/harmony-vchart` ^1.13.5 (used in `Graph.ets`), `@ohos/lottie` ^2.0.22 (declared, not imported; `common/animation.json` is unused) |
| Permissions | `ohos.permission.READ_MEDIA`, `ohos.permission.WRITE_MEDIA` (declared; the code only touches its own cache directory) |
| SysCaps | `syscap.json` adds NFC Core, CardEmulation, Tag and `FileManagement.File.FileIO` for `wearable` |
| Tested on | Huawei Watch 5 (README); does not work in the previewer or emulator |

## Layout

All paths under `entry/src/main/ets/`.

| Path | Role |
|---|---|
| `pages/Index.ets` | `Navigation` menu with Dashboard, Graph and Clear Watch buttons |
| `pages/Dashboard.ets` | `PageOneBuilder`: CPU and memory figures as text |
| `pages/Graph.ets` | `PageTwoBuilder`: VChart bar chart spec built from a `Cpu` snapshot |
| `pages/ClearWatch.ets` | `PageThreeBuilder`: list and clear buttons, status text, deleted file list |
| `viewmodel/CpuViewModel.ets`, `util/CpuHelper.ets` | Promise wrappers over `hidebug` calls (`viewmodel/CpuHelper.ets` is an identical unused copy) |
| `viewmodel/ClearWatchViewModel.ets`, `service/FileCleanerService.ets` | Cache listing and deletion with the filter above |
| `model/Cpu.ets` | Snapshot of CPU and memory values |

## Known gaps

- `CpuHelper.getGraphicsMemory` returns 0 before its promise resolves, so graphics memory always shows 0.
- `Dashboard` and `Graph` keep `cpu` in a plain field, so values set in `aboutToAppear` callbacks do not re-render.
- `FileCleanerService` deletes files with `fs.rmdir`, returns before `listFile` resolves and swallows errors; counts and deletion results are unreliable.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later (README: 5.1.0.828 SP1); the first sync runs `ohpm install` for VChart and Lottie.
2. Signing: `signingConfigs` in `build-profile.json5` is empty. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a physical watch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- New pages need a `@Builder` entry function and a `router_map.json` entry.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
