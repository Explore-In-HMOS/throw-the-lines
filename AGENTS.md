# Throw the Lines

Canvas game for the round watch screen in the style of "aa": a numbered wheel rotates and each tap fires the next pin from the bottom; a pin that lands too close to another one fails the level. 50 generated levels, each with more pins and, from level 4, pre-placed pins. Start screen with "NEW GAME" (and "CONTINUE" when a saved level exists), green PASSED and red FAILED screens, automatic advance after a pass. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

|  |  |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page drawn with `CanvasRenderingContext2D` |
| SDK | HarmonyOS 6.0.1(21) target, 5.0.1(13) compatible (`build-profile.json5`); hvigor model 6.0.1 |
| Kits | ArkUI only |
| Permissions | None |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| entry/src/main/ets/pages/Index.ets | Canvas, 16 ms render loop, tap hit testing for the start screen buttons |
| entry/src/main/ets/viewmodel/GameViewModel.ets | Game state, 16 ms update loop, pin flight, collision check (`minDiff` radians), level transitions |
| entry/src/main/ets/service/LevelService.ets | Builds the 50 `LevelConfig` entries |
| entry/src/main/ets/service/DrawService.ets | All drawing from a `DrawSnapshot` |
| entry/src/main/ets/model/ | `LevelConfig`, `PinData`, `ScreenState` |
| entry/src/main/ets/util/ConstantUI.ets | UI constants |

## How the game works

- `update()` turns the wheel by a fixed 0.028 rad per tick; `rotSpeed`, `directionChange` and `directionInterval` from `LevelService` are logged but not used.
- A pin attaches when it reaches the wheel rim; its angle is `PI - wheelAngle`, and it fails if any pin is closer than `minDiff`.
- The last level is saved with `AppStorage` key `aaw_last_level` (memory only, lost on exit); `savedLevel` is never read back, so "CONTINUE" never shows.
- Level capacity: `totalPins` plus pre-placed pins must fit around the wheel at `minDiff` spacing; from level 19 on they do not (see the batch findings).

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a Huawei watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
