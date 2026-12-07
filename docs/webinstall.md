---
title: UZG-01 - Web Installer
description: Web installer for XZG firmware on the UZG-01
---

<style>
  .md-content__button {
    display: none;
  }
  .pick-variant select {
    background: transparent;
    width: 300px;
    padding: 1px;
    font-size: 16pt;
    border: 1px solid #ddd;
    height: 51px;
    border-radius: 15px;
  }
</style>

# UZG-01 - Web Installer

The web installer flashes **[XZG Firmware](https://xzg.xyzroe.cc/)** by [xyzroe](https://github.com/xyzroe) to the ESP32 of your UZG-01. XZG is the successor of the original UZG firmware.

!!! warning "Before you flash"
    Installing from the browser writes a complete firmware image and can reset the device settings. Note your network settings first.

!!! tip "Already running the original UZG firmware v1.0.0?"
    According to its [release notes](https://github.com/mercenaruss/uzg-firmware/releases/tag/v1.0.0), you can update to XZG directly from the device web interface and keep your settings.

<ol>
  <li>Plug in your UZG-01 to a USB port and choose the firmware version.</li>
  <li id="coms">Hit "Install" and select the correct COM port. <a href="#coms" onclick="showSerialHelp(); return false;">No device found?</a></li>
  <li>Get XZG firmware installed and connected in less than 3 minutes!</li>
</ol>

<div class="pick-variant">
  <select id="xzg-version" aria-label="Choose the XZG firmware version">
    <option value="https://raw.githubusercontent.com/xyzroe/XZG/releases/20240914/manifest.json">XZG 20240914 (stable)</option>
    <option value="https://raw.githubusercontent.com/xyzroe/XZG/releases/20261115/manifest.json">XZG 20261115 (beta)</option>
  </select>
  <esp-web-install-button manifest="https://raw.githubusercontent.com/xyzroe/XZG/releases/20240914/manifest.json" class="button-connect">
    <button slot="activate" class="md-button md-button--primary">INSTALL</button>
    <span slot="unsupported">Use Chrome Desktop</span>
    <span slot="not-allowed">Not allowed to use this on HTTP!</span>
  </esp-web-install-button>
  <a href="http://xzg.local/" target="_blank" rel="noopener" class="md-button">OPEN DEVICE</a>
</div>

Choose the **stable** version unless you want to test new features: the author marks the beta *"use at your own risk"*. If `xzg.local` does not open, use the IP address shown in your router. Setup help is in the [XZG quick start](https://xzg.xyzroe.cc/quick-start/).

<br>Powered by <a href="https://esphome.github.io/esp-web-tools/" target="_blank">ESP Web Tools</a><br>

<script>
  (function () {
    var select = document.getElementById("xzg-version")
    var button = document.querySelector("esp-web-install-button")
    function apply() { button.setAttribute("manifest", select.value) }
    select.addEventListener("change", apply)
    apply()
  })()
  window.showSerialHelp = function () {
    document.getElementById("coms").innerHTML = `Hit "Install" and select the correct COM port.<br><br>
    You might be missing the drivers for your board.<br>
    Here are drivers for chip used in UZG-01 board:
    <a href="https://sparks.gogo.co.nz/ch340.html" target="_blank">CH340C</a><br><br>
    Make sure your USB cable supports data transfer.<br><br>
    `
  }
</script>
