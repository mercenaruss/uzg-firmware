---
title: Installation 
description: UZG Installation Instructions
---

# Installation

You can use UZG-01 either as Zigbee to Ethernet adapter or as Zigbee to USB adapter. Depending on the type you are going to use, you can connect you device.



## Zigbee2MQTT Setup
### Connection over Ethernet

1. Plug an RJ45 (Ethernet) cable into your device.

    !!! tip

        The UZG-01 has optoelectronic isolation, so it can be connected to a USB port of your PC and, at the same time, to an Ethernet/PoE cable.


2. Follow the [official Zigbee2MQTT set-up guide](https://www.zigbee2mqtt.io/guide/configuration/adapter-settings.html). You can run Zigbee2MQTT as a Linux package, a Docker container or a Home Assistant add-on.
3. In case of mDNS Zeroconf autodiscovery, your Zigbee2MQTT serial's settings should looks like:

    ```yaml
    serial:
      port: mdns://uzg-01
    ```
    
    !!! tip

        Zigbee2MQTT supports mDNS Zeroconf autodiscovery for the UZG-01 adapter. If you do not know the IP address of your UZG-01, you can use `port: mdns://zigstar-gw`. See the official Zigbee2MQTT page on [mDNS settings](https://www.zigbee2mqtt.io/guide/configuration/adapter-settings.html#mdns-zeroconf-discovery)

    If your router does not support mDNS Zeroconf autodiscovery, use the following in the `port:` setting:

    ```yaml
    serial:
      port: tcp://192.168.0.105:6638
      adapter: zstack
    ```
    where:

    -   `192.168.0.105` is an IP address of UZG-01 in your network;
    -   `6638` is a port of your UZG-01 adapter (default is **6638**, can be configured from Web Interface);

    

4. Run Zigbee2MQTT.  

### Connection over USB

1. Plug a USB-C cable into the device.
    !!! tip
        The UZG-01 has optoelectronic isolation, so it can be connected to a USB port of your PC and, at the same time, to an Ethernet/PoE cable.

    !!! warning
        **Drivers for the USB/UART converter:** the UZG-01 uses a CH340C USB/UART chip. If your system does not recognize the device, install the driver. We recommend the drivers from [CH34x (rectangular chip)](https://github.com/nodemcu/nodemcu-devkit/tree/master/Drivers)!

2. Follow the [official Zigbee2MQTT set-up guide](https://www.zigbee2mqtt.io/guide/configuration/adapter-settings.html). You can run Zigbee2MQTT as a Linux package, a Docker container or a Home Assistant add-on.
3. Use the following lines in `port:` settings:

    ```yaml
    serial:
      port: /dev/ttyUSB0
      adapter: zstack
    ```
    where:

    - `/dev/ttyUSB0` is an ID of UZG-01 device within your system

### Running Z2M in a Docker
Sample `docker-compose` settings that were tested successfully:
```yaml
version: '3'
services:
  zigbee2mqtt:
    container_name: zigbee2mqtt
    image: koenkk/zigbee2mqtt
    restart: unless-stopped
    network_mode: host
    privileged: true
    environment:
      - TZ=Europe/Berlin
    volumes:
      - /run/udev:/run/udev:ro
      - /home/pi/docker-containers/zigbee2mqtt:/app/data
```

![UZG-01 Zigbee2MQTT in Docker](assets/images/installation/z2m-docker-screenshot.webp){ data-title="UZG-01 Zigbee2MQTT in Docker" .skip-lightbox}
 
Key parameters and their definitions:

-   `network_mode: host` - the container has the same network access as the host machine. 
-   `privileged: true` - allows your container to access your host devices, important if you are using a USB connection.
-   `/home/pi/docker-containers/zigbee2mqtt` is a location of your Zigbee2MQTT configuration.yaml file.


## ZHA (Zigbee Home Automation) Setup
### Autodiscovery
Home Assistant 2023.1 and later includes LAN autodiscovery for the UZG-01. If mDNS is allowed by your network router, the set-up is straightforward:

1. Run your Home Assistant
2. Plug-in your UZG-01 to LAN (either by Ethernet or Wi-Fi).
3. Home Assistant shows a notification that a supported device was found and offers to set it up. 
    Confirm it and you are done: the UZG-01 is integrated into Home Assistant through the ZHA integration.

### Manual set-up
1. Go to Home Assistant
2. Click `Settings`
3. Go to `Devices & Services`
4. Click `Add integration` (right bottom corner)
5. Find «Zigbee Home Automation», click on it;
6. Between two options «Add Zigbee device» and «Zigbee Home Automation» choose `Zigbee Home Automation`;
7. Select serial port window - `Enter manually`
8. Radio type window - `ZNP = Texas Instruments Z-Stack ZNP … `
9. Serial port settings window
      - Serial device path: « socket://192.168.1.105:6638 », where 192.168.1.105 is IP address of your UZG-01;
      - port speed left by default 115200;
      - data flow control undefined (it does not matter for LAN adapters)
10. Press `Submit`.
11. Network formation window - `Erase network settings and form a new network`
12. Wait for Zigbee network and try to add some Zigbee end-device (e.g. sensor etc)
