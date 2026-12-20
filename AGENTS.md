# Wi-Fi P2P Manager

Smart wearable (HarmonyOS watch) codelab for Wi-Fi Direct (P2P) with Connectivity Kit `wifiManager`. One page toggles between two modes. Host mode removes any connected P2P group, creates a new group from a fixed `WifiP2PConfig` and shows its status. Client mode lists the SSIDs from the cached Wi-Fi scan (refreshed every 2 seconds) and, on Connect, calls `p2pConnect` when the configured group name appears in that list. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page with two child components |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`) |
| Kits | Connectivity Kit (`wifiManager`: `getScanInfoList`, `createGroup`, `removeGroup`, `getP2pLinkedInfo`, `p2pConnect`, `p2pPersistentGroupChange` and `p2pConnectionChange` events) |
| Permissions | `ohos.permission.GET_WIFI_INFO`, `ohos.permission.INTERNET` |
| Bundle name | `com.hmosdemos.wearable.how_to_make_p2p_wifi_connection` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Mode toggle (`ModeEnum`), shared `@State config: wifiManager.WifiP2PConfig`, 2 s polling of `getScanInfoList()` into `deviceList` |
| `entry/src/main/ets/components/HostMode.ets` | Registers P2P events, removes an existing group, calls `createGroup(config)` in `aboutToAppear`; unregisters in `aboutToDisappear` |
| `entry/src/main/ets/components/ClientMode.ets` | Connect button, SSID list, `p2pConnect(config)` |
| `entry/src/main/ets/components/DeviceInfo.ets` | Label/value pair used to show device address and group name |
| `entry/src/main/ets/constants/SizeConstants.ets`, `models/SizeConstant.ets` | Percentage width constants and their interface |
| `entry/src/main/ets/pages/test.json` | Empty file, not used |
| `entry/src/main/resources/base/element/string.json` | UI strings, including the client status messages |

## Before it runs

- The P2P config is hard-coded in `Index.ets` (`config`: `deviceAddress`, `passphrase`, `groupName`, `netId`, `goBand`). Set `deviceAddress` to the real peer MAC address and choose your own `groupName` and `passphrase`; host and client must use the same values.
- Two devices are needed: one in Host mode, one in Client mode. Wi-Fi must be on; the client only sees networks already present in the system scan results (the app does not start a scan).
- Switching to Host mode starts group creation immediately; switching back unmounts `HostMode` and drops its event listeners.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install` (no third-party packages).
2. Signing: `signingConfigs` in `build-profile.json5` is empty. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on two physical devices; Wi-Fi P2P does not work in the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Every `wifiManager.on(...)` needs a matching `off(...)` in `aboutToDisappear`.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) 2025 Explore-In-HMOS`.
