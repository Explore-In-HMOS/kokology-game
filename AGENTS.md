# Kokology Game

Personality quiz for the smart wearable (HarmonyOS watch). The home list offers 6 categories of 5 A/B questions each; after the last answer the result page shows one of two texts for the category (A if A answers outnumber B, otherwise B) and stores it in a history of the last 20 results. Taps give vibration feedback and the home list scrolls with the digital crown. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model; one `@Entry` page with `Navigation` (`NavigationMode.Stack`) and a `navDestination` builder; MVVM |
| SDK | HarmonyOS 5.1.1(19), target and compatible (`build-profile.json5`); hvigor model 6.0.0 |
| Kits | ArkData (`preferences`), Sensor Service Kit (`vibrator`), ArkUI (`onDigitalCrown`), Ability Kit |
| Permissions | `ohos.permission.VIBRATE` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `Navigation` host; routes `HomePage`, `GamePage`, `ResultPage`, `HistoryPage` |
| `entry/src/main/ets/pages/HomePage.ets` | Category list (crown scrolling), link to history |
| `entry/src/main/ets/pages/GamePage.ets` | One question at a time; pushes `ResultParam { answers, category }` |
| `entry/src/main/ets/pages/ResultPage.ets` | Counts A/B, shows the result, saves it to history |
| `entry/src/main/ets/pages/HistoryPage.ets` | Saved results, clear |
| `entry/src/main/ets/util/GameData.ets`, `ResultData.ets`, `Categories.ets` | Questions, the two results per category, category names |
| `entry/src/main/ets/util/HistoryStore.ets` | Preferences store `kokology_history`, key `history_list` (JSON, max 20) |
| `entry/src/main/ets/util/HapticFeedback.ets` | Click and success vibrations |
| `entry/src/main/ets/util/GlobalContext.ets` | Singleton context holder used by result and history pages |
| `entry/src/main/ets/viewmodel/`, `model/` | View models and `GameModel`, `ResultModel`, `ResultParam` |

## Gotchas

- `ResultPage` and `HistoryPage` read their context from `GlobalContext.getCntx()`, but nothing calls `GlobalContext.saveContext`, so preferences calls get an undefined context. Save the context in `EntryAbility` (or use `getUIContext().getHostContext()`) when working on history.
- Adding a category means a new question array, a new result entry, a name in `Categories.ets` and a new `case` in the view model switches.

## Build and run

1. Open the repository root in DevEco Studio 5.1.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
