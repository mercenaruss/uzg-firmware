---
title: Getting Started
description: Getting started with the UZG-01 - what is in the box, power and LED behaviour
---

# Getting started

The UZG-01 works as a Zigbee adapter: it transmits Zigbee packets over Ethernet, Wi-Fi or a serial (USB) connection. A Zigbee adapter lets you combine devices from various manufacturers (such as Tuya, IKEA, Xiaomi, Gledopto, Moes, Sonoff, and others) into a unified system. To use the UZG-01 you need a [Home Assistant](https://www.home-assistant.io/installation/) instance with [Zigbee2MQTT](https://www.zigbee2mqtt.io/guide/installation/) or the built-in ZHA integration.

### What is in the box?
- 1 x UZG-01 Zigbee Ethernet PoE USB Wi-Fi Adapter
- 1 x 3dB Antenna
- 1 x ZigStar Sticker

## Powering the device
The device can be powered either via Power over Ethernet (PoE) using an Ethernet cable or through a USB-C connector.

!!! tip

    The UZG-01 has optoelectronic isolation, so it can be connected to a USB port of your PC and, at the same time, to an Ethernet/PoE cable.

## LED behaviour
- <span class="led led--blue" aria-hidden="true"></span>**Blue** LED is the power LED. Default operation: On when the unit is connected to a power source.
- <span class="led led--red" aria-hidden="true"></span>**Red** LED is the operation mode LED. Default operation: On when the device is in Zigbee-to-USB mode and off when the device is in Zigbee-to-Ethernet mode.
- <span class="led led--yellow" aria-hidden="true"></span>**Yellow** LED is the Zigbee2MQTT connection LED. Default operation: On when Zigbee2MQTT has successfully connected to the device.

![UZG-01 LEDs on case](assets/images/uzg01-02.webp){ data-title="UZG-01 - LEDs on case" .skip-lightbox}

## Installation methods

- The UZG-01 adapter can be affixed to a wall using double-sided adhesive tape.
- Available in two colors to match your home interior: **black or white**
