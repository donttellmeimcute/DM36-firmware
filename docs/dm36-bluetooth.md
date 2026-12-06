<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
<!-- Copyright (c) 2026 lyra XE1POC -->

# DM36 Bluetooth data

The DM36 build adds an opt-in Bluetooth Low Energy (BLE) connection for codeplug data and the existing host debug protocol through the radio's built-in ET25SE module. The web CPS can use this connection to read and write the radio. This port has automated host tests; testing the complete current build on a physical DM36 remains pending.

**Headset audio and accessory PTT are not implemented by this change.** The data driver recognizes accessory event lines and keeps them out of the host byte stream. Those events do not press the radio's PTT or change its microphone and speaker routes.

## Enable and connect

1. Install the DM36 firmware with the existing **wired** installation procedure. See the [DM36 build and installation notes](dm36.md). Firmware installation and recovery still use the programming cable.
2. On the radio, select **Settings > Connections > Host port > Bluetooth**. The adjacent **Bluetooth status** row shows startup progress. **Ready** means that the module answered the identity query; **Connected** appears after host data arrives.
3. In the web CPS toolbar, set the **Radio connection** selector to **DM36 Bluetooth (experimental)**. Select **Read from Radio**, then choose the device named **ET25SE_BLE…** in the browser's device chooser. The suffix varies by module.
4. Keep the radio nearby and the page open while reading, editing, writing and verifying the codeplug. The connected status includes **Bluetooth**.
5. When finished, use **Disconnect Bluetooth** in the CPS and select **Cable** in the radio's **Host port** menu.

The Bluetooth selection applies only to the current runtime. **Every boot starts with Cable selected**, even if Bluetooth was selected before shutdown. The firmware serves one host port at a time. Select Cable before using the wired CPS or firmware installer.

The browser must provide Web Bluetooth in a secure context, such as the project's HTTPS site. Availability depends on the browser and operating system. If the CPS reports that Web Bluetooth is unavailable, use the cable. This implementation does not establish compatibility with the stock Baofeng phone app or classic Bluetooth serial ports.

If **Bluetooth status** shows **Fault**, select Cable and then Bluetooth to restart the module session. If it remains Ready after choosing the device, check that the client subscribed to notifications and sent a host request. A browser connection by itself does not establish the firmware's data session.

## Access and pairing

The known ET25SE BLE data service has **no authenticated BLE pairing requirement**. The browser's device chooser grants that page access to a device; it does not add authentication to the radio. A classic Bluetooth PIN does not protect this BLE service. While Bluetooth is the selected host port, a nearby device that connects can access the enabled CPS and debug commands. Enable this host port only while using it, and return to Cable afterward.

Some ET25SE modules have been observed advertising even when the radio's module control line is low. Seeing the device in a scan does not prove that the firmware has enabled its host service. Selecting Cable disables the module UART path and removes Bluetooth from the firmware's host dispatcher. The upstream discussion of pairing and access limitations is in [RadioFoundry PR #607](https://github.com/RadioFoundry/RadioFoundry/pull/607#issuecomment-6953284056).

## BLE interface

The service and characteristic mapping was measured on an upstream DM36 with module identity `ET25_BFDZ_V1004`. Use these UUIDs for a custom client:

| Purpose | UUID | Client operation |
| --- | --- | --- |
| Data service | `0000ffe1-0000-1000-8000-00805f9b34fb` | Discover the primary service |
| Radio to client | `0000ffe2-0000-1000-8000-00805f9b34fb` | Subscribe to notifications before sending a request |
| Client to radio | `0000ffe3-0000-1000-8000-00805f9b34fb` | Write host protocol bytes |

Send the normal host protocol bytes. The radio driver adds and removes the module's UART `DATA` envelopes; the BLE client must not add AT command headers. Notification and write boundaries are transport fragments, so the client must assemble complete protocol replies. The web CPS sends at most 20 bytes per GATT write, waits for each write, and serializes requests. These are conservative implementation limits, not a throughput or maximum-MTU claim.

For the legacy Open Firmware CPS protocol, request at most **512 data bytes per read**. Larger reads are refused before a reply header is sent while Bluetooth is selected. The web CPS applies this limit automatically and sends one fast-CPS DATA request at a time. MMDVM hotspot operation continues to use the cable.

The current board profile accepts a nonempty module identity and logs it. The observed `ET25_BFDZ_V1004` identity is evidence for the upstream unit, not a promise that every module firmware or hardware revision behaves identically.

## What has been verified

| Evidence | What it establishes |
| --- | --- |
| Historical upstream radio measurement | With the corrected UART3 pin selection, the ET25SE answered `AT+VER?` and a debug PING written to FFE3 returned through FFE2 notifications. This verifies the hardware route and BLE characteristic mapping on that upstream unit. |
| Current firmware host tests | Binary envelope parsing across arbitrary splits, partial UART writes, command timeouts, malformed input, queue limits, session teardown, and UART interrupt behavior while disabled or restarted. Dispatcher tests exercise debug and KISS framing and reset partial protocol sessions. |
| Current web CPS mock tests | BLE discovery and notifications, fragmented reads, paced writes, disconnect handling, and a simulated codeplug read/write/verify/reload workflow. |
| Still requiring a physical DM36 | Startup on this build, real browser/device interoperability, codeplug round trips, disconnect recovery and sustained transfer timing. Headset audio and accessory PTT also remain unfinished. |

The historical observation is recorded in [the upstream hardware notes at `e90556704`](https://github.com/joshuafuller/RadioFoundry/blob/e90556704/docs/spec/hardware-dm36.md) and the [successful end-to-end test report](https://github.com/RadioFoundry/RadioFoundry/pull/607#issuecomment-6931394487). The [historical transport specification](https://github.com/joshuafuller/RadioFoundry/blob/e90556704/docs/spec/bt-module-transport.md) describes the envelope and session model. Some earlier text in that specification predates the later radio measurement: the measured module answers the version query without a trailing `OK`, which the driver accepts.

After generating the DM36 source tree, the focused firmware checks can be run from the repository root:

```sh
make -C build/dm36/tests/host run-bluetooth
```

These tests run without a radio and do not prove wireless range, headset compatibility, microphone routing or RF behavior. Bluetooth firmware flashing is not supported; keep the wired installation and recovery path.

## Capture needed for headset and PTT

The remaining work needs a timestamped, bidirectional **115200 8N1** UART3 capture from a stock DM36: **PTA14 is MCU TX**, **PTA13 is MCU RX**, with a common ground and 3.3 V-compatible, input-only capture equipment. Record Bluetooth enable, headset discovery and connection, FM and DMR receive audio, switching between the radio and headset microphone/speaker, PTT accessory pairing, press/hold/release, disconnect while held, and reboot with paired accessories. Preserve complete bytes and identify the accessory models and each action's timestamp. This settles the command sequence and the release/disconnect events without reading vendor firmware.

If those commands do not establish the audio route, trace the module's labeled **LINEOUT** and **AF_BIAS** pads by continuity and scope measurement to identify the analog route and any switch-control pins. That evidence is needed before adding microphone/speaker routing or connecting accessory events to the normal PTT input path.
