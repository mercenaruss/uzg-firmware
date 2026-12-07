---
title: UZG-01 Gateway
description: ZigStar UZG Description of functionality
tags:
  - zigbee gateway poe
  - zigbee poe coordinator
  - zigbee ethernet gateway
  - zigbee poe bridge
  - ethernet zigbee
  - zigbee ethernet
hide:
  - tags
  - toc
  - navigation
glightbox: false
---

<style>
  .md-content__button {
    display: none;
  }
</style>

<div class="swiper">
  <div class="swiper-wrapper">
    <div class="swiper-slide">
      <img src="/assets/images/uzg01-04.webp" alt="UZG-01 with antenna, showing the SMA connector, USB-C port and Ethernet port">
    </div>
    <div class="swiper-slide">
      <img src="/assets/images/uzg01-01.webp" alt="UZG-01 close-up with SMA antenna connector, Ethernet port, USB-C port and control button">
    </div>
    <div class="swiper-slide">
      <img src="/assets/images/uzg01-02.webp" alt="UZG-01 top view with three LEDs (blue, red and yellow)">
    </div>
    <div class="swiper-slide">
      <img src="/assets/images/uzg01-05.webp" alt="UZG-01 with its dimensions marked">
    </div>
  </div>
  <div class="swiper-pagination"></div>
  <div class="swiper-button-prev"></div>
  <div class="swiper-button-next"></div>
</div>

[Buy on Elecrow](https://www.elecrow.com/zigstar-uzg-01-universal-zigbee-gateway.html){ .md-button .md-button--primary }


- Power the UZG-01 via **USB-C** or **PoE 802.3af**
- Zigbee over **LAN, USB and Wi-Fi** is supported.
- Main chips: **ESP32, LAN8720, CH340C**
- TI CC2652P2 with an integrated **+20 dBm amplifier**. The **new CC2652P7** is used from hardware revision v0.2.
- The TI CC2652P7 is used in all new hardware starting from v0.2 and supports up to 300 Zigbee devices.
- It supports both **Coordinator** and **Router** modes.
- **3 LEDs** provide feedback and alerts:
    - <span class="led led--blue" aria-hidden="true"></span>**Blue** - power indication
    - <span class="led led--red" aria-hidden="true"></span>**Red** - working mode (USB/LAN)
    - <span class="led led--yellow" aria-hidden="true"></span>**Yellow** - Zigbee2MQTT connection
- **DIY Pinouts** are available.
- Change working modes with just a **button press**.
    - **Single press** - switch between USB and LAN mode
    - **Hold (2-4 sec)** - turn the LEDs on/off
    - **Hold (4-8 sec)** - activate flashing mode
    - **Hold (10+ sec)** while powering up - reset the device to factory defaults
- Update **ESP32 and CC2652P** firmware over **LAN, Internet or USB**
- **Security**: authentication
- **Open Source Firmware**
- Compact size: **73 x 72 x 27 mm**
- **Plug & Play**, comes pre-flashed

<div class="video-embed" data-youtube="oRNvplBPBYA" data-title="UZG-01 product video"><a href="https://www.youtube.com/watch?v=oRNvplBPBYA" target="_blank" rel="noopener">Watch on YouTube</a></div>

