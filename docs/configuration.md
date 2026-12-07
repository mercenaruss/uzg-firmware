---
title: Configuration
description: UZG Configuration
---


# Configuration

!!! info "Which web interface is this?"
    The screenshots and menu names on this page show the **original UZG firmware**. If your device runs [XZG Firmware](https://xzg.xyzroe.cc/), its web interface looks different - see the [XZG quick start](https://xzg.xyzroe.cc/quick-start/). The button actions below are described for the original firmware.

The UZG-01 adapter can be configured either via a physical button or via the web interface.

## Configuring with Web-interface
To configure the operation via the web interface, connect the device to your LAN network and enter the IP address of the device in the browser of your laptop or phone. 

!!! tip
        UZG-01 adapter supports mDNS. If you do not know the adapter's IP address - just go to the address uzg-01.local in your browser (will work if your router supports mDNS)

Main parameters of the web interface:

- **"Status"** -  the current status of the device; no settings are available.
![Home](assets/images/configuration/home.png){ data-title="Page - Home" data-gallery="Web Interface"}
- **"General"** - Set the device operation mode and the LED behavior, or disable the LEDs.
![General](assets/images/configuration/general.png){ data-title="Page - General" data-gallery="Web Interface"}
- **"Ethernet"** - Ethernet settings (DHCP, IP address, etc.)
- **"Wi-Fi"** - Setting up access via Wi-Fi.
- **"Z2M & ZHA"** - Setting up access via Serial interface, configuration generator.
![Z2M & ZHA](assets/images/configuration/z2m-zha-config.png){ data-title="Page - Z2M & ZHA" data-gallery="Web Interface"}
- **"Security"** - Setting security parameters, such as login, disabling the web interface, IP whitelist.
![Security](assets/images/configuration/security.png){ data-title="Page - Security" data-gallery="Web Interface"}
- **"System & Tools"** - General system features such as over-the-air updates, rebooting the ESP32 and CC2652P, and the hostname.
![System & Tools](assets/images/configuration/system-tools.png){ data-title="Page - System & Tools" data-gallery="Web Interface"}
- **"About"** - Open a support ticket, open the manual, get the latest firmware or report an issue on GitHub.

## Configuring with Button
Using the physical button, the following settings are possible:

1. **Operating mode**: Change from *Zigbee-to-Ethernet* to *Zigbee-to-USB* and vice versa with *short press of the button*.
2. **LEDs Behavior**: *Long press (2-4 sec)* - turns off the LEDs, another *long press(2-4 sec)* - switches the LEDs to the default operating mode.
3. **Enabling Flashing Mode** : Long press(4-10 sec) will enable Flashing mode, this should be used in USB mode for fast flashing

![Control Button](assets/images/configuration/button.webp){ data-title="Control Button" data-gallery="Control Button" .skip-lightbox}

!!! tip
    Button controls LED with rebooting. You can toggle LEDs without rebooting via web-interface (see System and Tools)

## Reset to factory defaults

Follow next procedure:

1. Switch off UZG-01
2. Hold Button pressed during power up for 10+ seconds
3. You device is reset to factory defaults