# How To Build System Event Monitor

HarmonyOS smart watch codelab that subscribes to common system events with `commonEventManager` and shows them in a live feed on one round-screen page. A primary button starts and stops listening (battery low/okay, power connected/disconnected, screen on/off, timezone changed, connectivity change); a second button publishes a custom "ping" event that the same subscriber receives, which is the reliable check on the emulator. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with `NavPathStack` hosting one `MainPage` component |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`) |
| Kits | Basic Services Kit (`commonEventManager`), Performance Analysis Kit (`hilog`) |
| Permissions | None |
| Dependencies | None (no OHPM packages) |
| Tested on | Huawei Watch 5, DevEco Studio emulator |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `Navigation` host in stack mode |
| `entry/src/main/ets/pages/MainPage.ets` | Status chip, Start/Stop/Retry button, ping button, feed (newest first, max 20) |
| `entry/src/main/ets/services/CommonEventService.ets` | Singleton `commonEventService`: `createSubscriber`, `subscribe`, `unsubscribe`, `publish` |
| `entry/src/main/ets/constants/EventActions.ets` | `SUBSCRIBED_ACTIONS`, `CUSTOM_PING_ACTION`, labels and severities |
| `entry/src/main/ets/constants/UiConstants.ets` | `MAX_FEED_LENGTH` (20), feedback auto-hide (2 s), copy and paddings |
| `entry/src/main/ets/components/` | `EventCard`, `StatusChip`, `PrimaryActionButton`, `EmptyFeed` |
| `entry/src/main/ets/model/` | `EventRecord`, `MonitorState` (IDLE, LISTENING, ERROR) |
| `entry/src/main/ets/utils/Formatters.ets` | `HH:mm:ss` timestamps, monotonic record id |
| `entry/src/main/ets/entryability/EntryAbility.ets` | Calls `commonEventService.dispose()` in `onWindowStageDestroy` |

## How it works

- One subscriber covers all actions in `SUBSCRIBED_ACTIONS`; to add an event, append it there and give it a label in `describeAction`.
- The custom action is `com.hmosdemos.wearable.event_monitor.CUSTOM_PING` with payload `data: 'ping'`. The ping button only works while listening.
- Monitoring is started and stopped by the user only; leaving the page does not unsubscribe, the ability teardown does.
- Charging and battery events may not fire on the emulator; verify them on a watch.
- Events that need a permission are not subscribed. Adding one means adding `requestPermissions` to `module.json5` and the README.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later (API 21 SDK); the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
