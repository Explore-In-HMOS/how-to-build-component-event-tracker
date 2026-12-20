# How To Build Component Event Tracker

HarmonyOS smart watch codelab that attaches ArkUI component events to small working demos and shows their payloads: a box that grows and shrinks (`onAreaChange`, `onSizeChange`), a scrolling list of 8 cards with an impression counter (`onVisibleAreaApproximateChange` at ratios 0 / 0.5 / 1) that can be mounted and unmounted by tap (`onAppear`, `onDisAppear`), and an accessibility hover target (`onAccessibilityHover`). A dashboard shows a counter per event type and a timeline of the last 30 events. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI state management V2 (`@ComponentV2`, `@ObservedV2`, `@Trace`, `@Local`), Stage model, MVVM |
| SDK | HarmonyOS 6.1.0(23), target and compatible (`build-profile.json5`) |
| Kits | ArkUI, Ability Kit, Performance Analysis Kit (`hilog`, domain `0x9527`, tag `EventProbe`) |
| Permissions | None |
| Bundle name | `com.hmosdemos.wearable.how_to_build_component_event_tracker` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `Navigation` host with the `routeMap` builder; pushes the dashboard on appear; back on the dashboard calls `terminateSelf()` |
| `entry/src/main/ets/views/DashboardPage.ets` | Counters per event type, timeline, reset, links to the three probes |
| `entry/src/main/ets/views/LayoutProbePage.ets` | Animated box with `onAreaChange` / `onSizeChange` |
| `entry/src/main/ets/views/ImpressionProbePage.ets` | Card list with visible-area, appear and disappear events |
| `entry/src/main/ets/views/AccessibilityProbePage.ets` | Hover target with `onAccessibilityHover` |
| `entry/src/main/ets/viewmodels/` | One view model per screen (`DashboardViewModel`, `LayoutProbeViewModel`, `ImpressionProbeViewModel`, `AccessibilityProbeViewModel`) |
| `entry/src/main/ets/services/EventLogService.ets` | `log(type, payload)`: bumps the counter, prepends to the log (cap `MAX_ENTRIES = 30`), writes `hilog` |
| `entry/src/main/ets/services/NavigationService.ets` | Singleton `NavPathStack` and the `Page` route names |
| `entry/src/main/ets/model/EventModels.ets`, `EventLogStore.ets` | `EventType` enum (5 types), labels, `LogEntry`, `CardItem`; observable singleton store |
| `entry/src/main/ets/utils/Formatters.ets`, `GlobalContext.ets` | `Length` to number, clock time; UIAbility context holder |

## How events are recorded

- Every probe calls `EventLogService.log(EventType.X, payload)`; the store replaces `counts` and `entries` with new arrays so `@Trace` picks up the change.
- State writes made from inside layout and visibility callbacks are deferred with `setTimeout(..., 0)` to avoid changing state during layout.
- The layout probe currently only shows the last area/size payload on its own screen; it does not call `EventLogService.log`, so the Area and Size counters on the dashboard stay at 0.
- The hover probe reports nothing unless accessibility (screen reader) mode is on in the watch settings.
- Counters and the log are in memory only.

## Build and run

1. Open the repository root in DevEco Studio 6.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Use state management V2 throughout; do not mix V1 decorators (`@State`, `@Component`) into these screens.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
