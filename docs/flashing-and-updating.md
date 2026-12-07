---
title: Flashing and updating
description: Flashing and updating instructions
---

# Flashing and updating

There are two main modules in UZG-01 that can be flashed and updated, these are:

- [**ESP32**](#update-esp32), which is responsible for all other operation of the device: connection to Ethernet and Wi-Fi, operation of additional systems such as LEDs. The recommended firmware for this module is [XZG Firmware](https://xzg.xyzroe.cc/), available from the [XZG releases](https://github.com/xyzroe/XZG/releases)
- [**CC2652P7**](#update-zigbee-cc2652p), which controls the Zigbee network. It is flashed with Z-Stack 3.x.0 firmware available at the [Official Z-Stack 3.x.0 repository:](https://github.com/Koenkk/Z-Stack-firmware/releases)

!!! tip
    Both ESP32 and CC2652P7 modules can be updated remotely. You do not need to have physical access to the device. Please read the next sections for updating both chips.

## Update ESP32

### Updating ESP32 through the browser

1. Connect your UZG-01 to the PC.
2. Follow this link [UPDATE FIRMWARE ONLINE](webinstall.md) and press "**INSTALL**" button at that page.

### Updating ESP32 Over the Air (distantly)
If your UZG-01 device has a LAN connection, you can update the ESP32 firmware remotely via Over-the-Air (OTA) updates feature. To update the firmware via OTA, follow these steps:

1. Download the **`XZG_YYYYMMDD.ota.bin`** file of the stable release from the [XZG releases](https://github.com/xyzroe/XZG/releases);
2. Go to the web interface of the device;
3. Use the ESP32 firmware update option and upload the file;
4. Wait for the update to finish and let the device reboot.

!!! note
    Menu names depend on the firmware installed on your device. If you still run the original UZG firmware, see the [release notes of v1.0.0](https://github.com/mercenaruss/uzg-firmware/releases/tag/v1.0.0) for moving to XZG.

### Updating ESP32 via USB

If your UZG-01 device is not connected to LAN or you want to flash ESP32 via USB for other reasons, it can be easily done via USB cable. 

For this purposes you need:

- A computer with Windows or Mac installed
- USB - Type-C cable.

To flash via USB, follow these steps:

1. Download the flashing software. Recommended is ESP_Flasher, can be downloaded from [Official repository on Github](https://github.com/Jason2866/ESP_Flasher/releases);
2. Download the **`XZG_YYYYMMDD.full.bin`** file of the stable release from the [XZG releases](https://github.com/xyzroe/XZG/releases);
3. Using USB cable, connect UZG-01 to your computer;
4. Make sure you have installed the drivers for the USB/UART converter built into your UZG-01.
5. Run the ESP_Flasher program and
    - Select Serial-port in the Serial port section;
    - In the Firmware section, select the file with your firmware;
    - Press the "Flash ESP" button.
6. Wait for the firmware to complete.

    ![ESP Flasher - complete](assets/images/flashing/esp32/esp-flasher.webp){ data-title="ESP Flasher - complete" data-gallery="esp-flasher"}

## Update Zigbee CC2652P

User can flash Zigbee SoC (a Texas Instruments CC2652P) any of the tools described at [Zigbee2MQTT](https://www.zigbee2mqtt.io/guide/adapters/#flashing-cc1352-cc2652-cc2538-based-adapters).

Below you can find detail manuals for few flashing options from those links.

| Coordinator | Router |
|-------------|--------|
| [CC1352P7_coordinator_*.zip](https://github.com/Koenkk/Z-Stack-firmware/releases) | [CC1352P7_Router.zip](https://github.com/mercenaruss/zigstar_gateways/blob/main/files/Firmware/CC1352P7_Router.zip)|


### Over-the-Air

!!! tip
    Update over Ethernet can be done distantly without a physical access to your device!

Currently available methods are: [Home Assistant Addon](#ha-addon-ethernet) & [ZigStar Multi Tool](#multi-tool-ethernet)

#### HA Addon - Ethernet

Home Assistant add-ons that let you easily flash new firmware on your ZigStar coordinators.

[![Open your Home Assistant instance and show the add add-on repository dialog with a specific repository URL pre-filled.](assets/images/ha-add-addon-repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fmercenaruss%2Fzigstar_addons)

Adding this add-ons repository to your Home Assistant instance is pretty easy. In the
Home Assistant add-on store, a possibility to add a repository is provided.

Use the following URL to add this repository:

```txt
https://github.com/mercenaruss/zigstar_addons
```

1. Add repository to your Home Assistant instance
2. Install *ZigStar: TI CC2652 Flasher Add-on*
3. Choose correct settings and start addon[^1]

Until detailed instructions are available, please watch this video with English subtitles:

<div class="video-embed" data-youtube="DxFUbIeYUgU" data-title="ZigStar Home Assistant add-on for flashing - video"><a href="https://www.youtube.com/watch?v=DxFUbIeYUgU" target="_blank" rel="noopener">Watch on YouTube</a></div>

[^1]: A detailed video instruction will be provided soon.

#### Multi Tool - Ethernet

1. Download latest Zigbee firmware. The UZG-01 is based on the CC2652P from Texas Instruments and uses Z-Stack firmware. You can find the latest releases at [Koenkk Z-Stack firmware on Github](https://github.com/Koenkk/Z-Stack-firmware/releases).<br>

    !!! danger
        Currently we are moving to new Texas Instruments Chip - **CC2652P7** what will support up to 300 devices<br>
        First users of UZG-01 are still using **CC2652P2** chip

    !!! danger "Choose correct firmware:"
        UZG-01 - Use firmware with a tag **"..launchpad_coordinator_"**;<br>
        UZG-01 v0.2+ - Use firmware with a tag **"CC1352P7"**;

2. Download [ZigStar MultiTool](https://github.com/xyzroe/ZigStarGW-MT/releases) - choose the right version for your OS;
3. Connect your UZG-01 and the PC you flash from to the same LAN with an Ethernet cable. This is important: Wi-Fi can introduce delays and is not suitable for flashing. Flash only over an Ethernet connection;
4. Open Flashing tool and make the following settings:

    - IP address and port of your UZG-01 will be identified automatically `192.168.110.122:6638` (1) 
    { .annotate }
        1. **192.168.110.122** is an IP address and **6638** - port

    - click button `...` and select your Zigbee firmware, downloaded at stage 1;
    - Put active checkboxes `Erase`, `Write`, `Verify`, and `Auto BSL`;
    - Press `Start` button

    ![Multi-Tool flasher - finish flashing](assets/images/flashing/cc2652p/multi-tool/multi-tool.webp){ data-title="Multi-Tool flasher - finish flashing" data-gallery="multi-tool"}

    !!! warning
        Zigbee connectivity (e.g. Zigbee2MQTT or ZHA) should be disconnected. Flashing is impossible when the adapter is in *active* state.

    !!! danger
        It is crucial that you download the correct firmware for your gateway as using the wrong firmware will disable the BSL and you will need an external debugger / programmer to flash your gateway again.

5. Wait until the process is completed: the progress bar contains the message **"100%"** and below text **All is Ok. Restarting Zigbee**. Flashing takes about 8 minutes;

6. That is it. Flashing is done. You can use your device now with the new Zigbee firmware. Proceed with [installation](installation.md/#installation)
      
### Over-the-USB

#### Multi Tool - USB

1. Download latest Zigbee firmware. The UZG-01 is based on the CC2652P from Texas Instruments and uses Z-Stack firmware. You can find the latest releases at [Koenkk Z-Stack firmware on Github](https://github.com/Koenkk/Z-Stack-firmware/releases). 

    !!! danger
        Currently we are moving to new Texas Instruments Chip - **CC2652P7** what will support up to 300 devices<br>
        First users of UZG-01 are still using **CC2652P2** chip

    !!! danger "Choose correct firmware:"
        UZG-01 - Use firmware with a tag **"..launchpad_coordinator_"**;<br>
        UZG-01 v0.2+ - Use firmware with a tag **"CC1352P7"**;

2. Download [ZigStar MultiTool](https://github.com/xyzroe/ZigStarGW-MT/releases/tag/v0.3.5) - choose the right version for your OS;
3. Connect your UZG-01 to your network and USB port;
4. Be sure, that your PC has USB drivers and UZG-01 USB is recognized. If no, please install.
5. Change your UZG-01 mode to Zigbee-to-USB by pressing once Control Button.<br>
    When UZG-01 is in USB-Mode please hold 4-8 seconds to activate Flashing Mode

    ![BSL Mode](assets/images/flashing/cc2652p/ti-fp2/bsl-mode.webp){ data-title="Flash programmer 2 - BSL Mode" data-gallery="flash-programmer2"}

6. Open Flashing tool and make the following settings:

    - IP address and port of your UZG-01 will be identified automatically `192.168.110.122:6638` (1) 
    { .annotate }
        1. **192.168.110.122** is an IP address and **6638** - port

    - click button `...` and select your Zigbee firmware, downloaded at stage 1;
    - Put active checkboxes `Erase`, `Write`, `Verify`, and `Auto BSL`;
    - Press `Start` button

    ![Multi-Tool flasher - finish flashing](assets/images/flashing/cc2652p/multi-tool/multi-tool.webp){ data-title="Multi-Tool flasher - finish flashing" data-gallery="multi-tool"}

    !!! warning
        Zigbee connectivity (e.g. Zigbee2MQTT or ZHA) should be disconnected. Flashing is impossible when the adapter is in *active* state.

    !!! danger
        It is crucial that you download the correct firmware for your gateway as using the wrong firmware will disable the BSL and you will need an external debugger / programmer to flash your gateway again.

7. Wait until the process is completed: the progress bar contains the message **"100%"** and below text **All is Ok. Restarting Zigbee**. Flashing takes about 8 minutes;

8. That is it. Flashing is done. You can use your device now with the new Zigbee firmware. Proceed with [installation](installation.md/#installation)

#### SmartRF FP2 - USB
!!! tip
    Texas Instruments is a manufacturer of Zigbee SoC CC2652P which is used in UZG-01 adapter. The most "original" method is to use official flasher but it is more complicated process.

1. Download latest Zigbee firmware. The UZG-01 is based on the CC2652P from Texas Instruments and uses Z-Stack firmware. You can find the latest releases at [Koenkk Z-Stack firmware on Github](https://github.com/Koenkk/Z-Stack-firmware/releases). 

    !!! danger
        Currently we are moving to new Texas Instruments Chip - **CC2652P7** what will support up to 300 devices<br>
        First users of UZG-01 are still using **CC2652P2** chip

    !!! danger "Choose correct firmware:"
        UZG-01 - Use firmware with a tag **"..launchpad_coordinator_"**;<br>
        UZG-01 v0.2+ - Use firmware with a tag **"CC1352P7"**;

2. Download official Texas Instruments [Flash Programmer 2](https://www.ti.com/tool/FLASH-PROGRAMMER);
3. Install Flash Programmer 2;
4. Connect your UZG-01 to your network and USB port;
5. Be sure, that your PC has USB drivers and UZG-01 USB is recognized. If no, please install.
6. Change your UZG-01 mode to Zigbee-to-USB by pressing once Control Button.<br>
    When UZG-01 is in USB-Mode please hold 4-8 seconds to activate Flashing Mode

    ![Flash programmer 2 - BSL Mode](assets/images/flashing/cc2652p/ti-fp2/bsl-mode.webp){ data-title="Flash programmer 2 - BSL Mode" data-gallery="flash-programmer2"}

7. Open your Flash Programmer 2 from step 3. At the left window `Connected devices` click on `Unknown` and below at `Selected target` choose `CC2652P`;

    - Select firmware file under the Flash images(s) with the option `Single`;
    - Make active checkboxes `Erase` (All unprotected pages), `Program` (Entire source file), `Verify` (CRC check)
    - Be very careful: `Disable bootloader` must remain **UNCHECKED**. Otherwise you will not be able to flash the CC2652P via USB or LAN, only with an external programmer;
    - Press the `Start` button (with Triangular) to Start the flashing.
    - Wait until the message `Success!` is appeared at the progressbar and Status window states `Reset of target successful`.

    ![Flash programmer 2 - to select target device](assets/images/flashing/cc2652p/ti-fp2/smartrf-flashing.webp){ data-title="Flash programmer 2 - to select target device" data-gallery="flash-programmer2"}

    !!! warning
        `Disable bootloader` should remain **UNCHECKED**

8. That is it. Flashing is done. You can use your device now with the new Zigbee firmware. Proceed with [installation](installation.md/#installation)

### Update with HW flasher
UZG-01 adapter contains DIY pinouts that enable users to flash directly over JTAG. Please note, that pin-outs are 2.54mm size. 
