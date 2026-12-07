---
title: Which firmware do I need?
description: Find the right Zigbee and ESP32 firmware for your UZG-01 hardware revision
hide:
  - tags
tags:
  - firmware
  - flashing
  - coordinator
  - router
---

# Which firmware do I need?

The UZG-01 has two firmware parts:

1. **Zigbee firmware** - runs on the Zigbee chip and decides if the device works as a **coordinator** or a **router**. Download it from the [Z-Stack firmware releases](https://github.com/Koenkk/Z-Stack-firmware/releases).
2. **ESP32 firmware** - runs on the ESP32 and provides the network connection and web interface. The recommended choice is [XZG Firmware](https://xzg.xyzroe.cc/): flash it with the [Web Installer](webinstall.md) or download it from the [XZG releases](https://github.com/xyzroe/XZG/releases).

!!! danger "Choose the Zigbee firmware carefully"
    Using the wrong firmware disables the bootloader (BSL), and you will then need an external debugger/programmer to flash the device again. Check your hardware revision first.

## Zigbee firmware

Open the newest **Z-Stack_3.x.0_coordinator_YYYYMMDD** release (or the *router* release for a router) and pick the file from its *Assets* list. File names end with the release date, written here as `YYYYMMDD`.

| Hardware | Zigbee chip | Coordinator file | Router file |
|---|---|---|---|
| UZG-01 (first hardware) | CC2652P2 | `CC1352P2_CC2652P_launchpad_coordinator_YYYYMMDD.zip` | `CC1352P2_CC2652P_launchpad_router_YYYYMMDD.zip` |
| UZG-01 **v0.2+** | CC2652P7 | `CC1352P7_coordinator_YYYYMMDD.zip` | `CC1352P7_router_YYYYMMDD.zip` |

!!! note
    The CC2652P7 in v0.2+ supports up to 300 Zigbee devices. In short: *UZG-01* uses the file with **launchpad_coordinator**, and *UZG-01 v0.2+* uses the file with the tag **CC1352P7**.

### Coordinator or router?

| I want to... | Use |
|---|---|
| Use the UZG-01 with Zigbee2MQTT or ZHA | the **coordinator** file |
| Extend the range of my network with a second device | the **router** file - see [Run UZG-01 as a Zigbee router](faq-and-lifehacks.md#run-uzg-01-as-a-zigbee-router) |

## ESP32 firmware

| I want to... | Use |
|---|---|
| Use the UZG-01 as a Zigbee gateway (recommended) | [XZG Firmware](https://xzg.xyzroe.cc/), stable release - the [Web Installer](webinstall.md) offers it by default |
| Keep the original UZG firmware (no longer developed) | the [UZG-01 firmware repository](https://github.com/mercenaruss/uzg-firmware/) |
| Use it as an ESPHome Bluetooth proxy (optionally with Zigbee) | the ESPHome variants on the [BTProxy page](bt-proxy.md) |

## Next step

Flash the files following [Flashing and Updating](flashing-and-updating.md), then [connect to Zigbee2MQTT or ZHA](installation.md).
