---
draft: true
description: Hardware and Interface Usage for reComputer Mini J401 v2
title: reComputer Mini J401 v2 Hardware and Interface Usage
keywords:
  - reComputer Mini
  - J401
  - v2
  - Hardware
  - Interface
  - I/O
image: https://media-cdn.seeedstudio.com/media/catalog/product/cache/bb49d3ec4ee05b6f018e93f896b8a25d/placeholder.jpg
slug: /jetson/recomputer_j401_mini_v2_hardware_and_interface_usage
aliases:
  - /recomputer_jetson_mini_v2_hardware_and_interface_usage
sku: TBD
last_update:
  date: 12/07/2026
  author: TBD
createdAt: '2026-12-07'
updatedAt: '2026-12-07'
url: https://wiki.seeedstudio.com/jetson/recomputer_j401_mini_v2_hardware_and_interface_usage/
---

import JetsonProductDocNav from '@site/src/components/jetson/JetsonProductDocNav';
import {miniJ40V2DocNav} from '@site/src/data/jetson/productDocNavigation';

# reComputer Mini J401 v2 Hardware and Interface Usage

<JetsonProductDocNav {...miniJ40V2DocNav} />

<div className="jetson-product-page">

<p>This wiki introduces the various hardware interfaces and connectors on the reComputer Mini J401 v2, and explains how to use them to expand your projects. The carrier board provides MIPI-CSI camera inputs, CAN bus, UART, I2C, GPIO, I2S, HDMI 2.1, USB 3.2, and Gigabit Ethernet in a compact 63 x 95 x 56 mm form factor.</p>

## Hardware Overview

<!-- TODO: Add hardware overview images -->

<div className="jetson-product-hardware-gallery">
  <figure>
    <img src="TBD" alt="TBD" />
    <figcaption>TBD</figcaption>
  </figure>
</div>

## Carrier Board Specifications

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr>
      <th colSpan={2}>Category</th>
      <th>Specification</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowSpan={12}>I/O</td>
      <td>Ethernet</td>
      <td>1x RJ45 Gigabit Ethernet</td>
    </tr>
    <tr>
      <td>USB</td>
      <td>2x USB 3.2 Type-A (10 Gbps) + 1x USB 3.0 Type-C (Recovery / Device)</td>
    </tr>
    <tr>
      <td>Camera</td>
      <td>2x MIPI-CSI (4-lane 22-pin)</td>
    </tr>
    <tr>
      <td>Display</td>
      <td>1x HDMI 2.1</td>
    </tr>
    <tr>
      <td>CAN</td>
      <td>1x CAN FD (4-pin, JST GH-1.25)</td>
    </tr>
    <tr>
      <td>Debug</td>
      <td>1x Debug UART (4-pin, JST GH-1.25)</td>
    </tr>
    <tr>
      <td>I2C</td>
      <td>1x I2C (4-pin, JST GH-1.25)</td>
    </tr>
    <tr>
      <td>UART</td>
      <td>1x UART (4-pin, JST GH-1.25)</td>
    </tr>
    <tr>
      <td>GPIO</td>
      <td>1x SPI/GPIO (5-pin, JST GH-1.25)</td>
    </tr>
    <tr>
      <td>I2S</td>
      <td>1x I2S (6-pin, JST GH-1.25)</td>
    </tr>
    <tr>
      <td>Fan</td>
      <td>1x 12V PWM Fan (4-pin) + 1x 5V PWM Fan (4-pin)</td>
    </tr>
    <tr>
      <td>RTC</td>
      <td>1x RTC (2-pin)</td>
    </tr>
    <tr>
      <td rowSpan={2}>Expansion</td>
      <td>M.2 Key M</td>
      <td>1x M.2 Key M (2242) PCIe Gen4.0 x4 for NVMe SSD - 128 GB included</td>
    </tr>
    <tr>
      <td>M.2 Key E</td>
      <td>1x M.2 Key E (2230) PCIe + USB for Wi-Fi / Bluetooth module (included)</td>
    </tr>
    <tr>
      <td colSpan={2}>EEPROM</td>
      <td>1x EEPROM (2Kbit, FT24C02A, I2C address 0x57) — Carrier board configuration</td>
    </tr>
    <tr>
      <td rowSpan={2}>Buttons</td>
      <td>Reset</td>
      <td>1x Reset button</td>
    </tr>
    <tr>
      <td>Recovery</td>
      <td>1x Recovery button</td>
    </tr>
    <tr>
      <td>Power</td>
      <td>Input</td>
      <td>9-20 V DC via XT30 connector</td>
    </tr>
    <tr>
      <td colSpan={2}>LED</td>
      <td>3x LED (PWR / ACT / RGB USR)</td>
    </tr>
    <tr>
      <td colSpan={2}>Dimensions (WxDxH)</td>
      <td>63 mm x 95 mm x 56 mm</td>
    </tr>
    <tr>
      <td colSpan={2}>Weight</td>
      <td>380 g</td>
    </tr>
    <tr>
      <td colSpan={2}>Installation</td>
      <td>Desk, DIN-Rail</td>
    </tr>
  </tbody>
</table>
</div>

## Ethernet {#ethernet}

<p>The carrier board provides one RJ45 Gigabit Ethernet port with integrated ESD protection and magnetics.</p>

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr><th>Parameter</th><th>Value</th></tr>
  </thead>
  <tbody>
    <tr><td>Connector</td><td>RJ45 with integrated magnetics</td></tr>
    <tr><td>Speed</td><td>10/100/1000 Mbps</td></tr>
    <tr><td>ESD Protection</td><td>TPD4E02B04</td></tr>
  </tbody>
</table>
</div>

## USB {#usb}

<p>The reComputer Mini J401 v2 provides three USB ports:</p>

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr><th>Port</th><th>Type</th><th>Speed</th><th>Function</th></tr>
  </thead>
  <tbody>
    <tr><td>USB 1</td><td>USB 3.2 Type-A</td><td>10 Gbps</td><td>Data</td></tr>
    <tr><td>USB 2</td><td>USB 3.2 Type-A</td><td>10 Gbps</td><td>Data</td></tr>
    <tr><td>USB 3</td><td>USB 3.0 Type-C</td><td>5 Gbps</td><td>Recovery / Device mode</td></tr>
  </tbody>
</table>
</div>

<p>The USB Type-C port supports DRP (Dual Role Port) via the HD3SS3220RNHR USB-C controller, which handles CC detection and USB 2.0 / SuperSpeed muxing. This port is used for Force Recovery Mode flashing.</p>

## MIPI-CSI Camera {#camera}

<p>The carrier board provides 2x MIPI-CSI connectors for camera input, each supporting a 4-lane MIPI CSI-2 interface.</p>

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr><th>Connector</th><th>Reference</th><th>Type</th><th>Lanes</th></tr>
  </thead>
  <tbody>
    <tr><td>CSI-0</td><td>J11</td><td>22-pin 0.5mm FPC (MTFP65-822SWN-19A72)</td><td>4-lane</td></tr>
    <tr><td>CSI-1</td><td>J13</td><td>22-pin 0.5mm FPC (MTFP65-822SWN-19A72)</td><td>4-lane</td></tr>
  </tbody>
</table>
</div>

<!-- TODO: Add MIPI-CSI pinout diagram -->

<div className="jetson-product-hardware-gallery">
  <figure>
    <img src="TBD" alt="MIPI-CSI pinout" />
    <figcaption>MIPI-CSI pinout - TBD</figcaption>
  </figure>
</div>

## HDMI 2.1 {#hdmi}

<p>1x HDMI 2.1 output for external display connectivity. Maximum resolution depends on the Jetson module:</p>

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr><th>Module</th><th>Max Resolution</th></tr>
  </thead>
  <tbody>
    <tr><td>Orin NX 16GB (J4012 v2)</td><td>4K @ 60Hz</td></tr>
    <tr><td>Orin Nano 8GB (J3011 v2)</td><td>4K @ 30Hz</td></tr>
  </tbody>
</table>
</div>

## CAN Bus {#can}

<p>The carrier board provides one CAN FD bus interface via a 4-pin JST GH-1.25 connector (J8). The CAN transceiver is the TJA1042T/3, supporting CAN FD with a switchable 120&Omega; termination resistor.</p>

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr><th>Pin</th><th>Signal</th><th>Description</th></tr>
  </thead>
  <tbody>
    <tr><td>1</td><td>CAN_H</td><td>CAN High</td></tr>
    <tr><td>2</td><td>CAN_L</td><td>CAN Low</td></tr>
    <tr><td>3</td><td>GND</td><td>Ground</td></tr>
    <tr><td>4</td><td>VCC (5V)</td><td>CAN bus power (5V)</td></tr>
  </tbody>
</table>
</div>

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr><th>Parameter</th><th>Value</th></tr>
  </thead>
  <tbody>
    <tr><td>Connector</td><td>J8, JST GH-1.25-4A (1.25mm pitch)</td></tr>
    <tr><td>Transceiver</td><td>TJA1042T/3 (CAN FD)</td></tr>
    <tr><td>Termination</td><td>120&Omega; switchable (CAN_120R_EN)</td></tr>
    <tr><td>Standby Mode</td><td>Supported (CAN_STBY)</td></tr>
    <tr><td>Power</td><td>5V from VDD_5V_CAN</td></tr>
  </tbody>
</table>
</div>

## UART {#uart}

<p>The carrier board provides one UART interface (UART1) via a 4-pin JST GH-1.25 connector (J6). Signal levels are 3.3V, shifted from the module's 1.8V via a TXB0302 level shifter.</p>

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr><th>Pin</th><th>Signal</th><th>Description</th></tr>
  </thead>
  <tbody>
    <tr><td>1</td><td>GND</td><td>Ground</td></tr>
    <tr><td>2</td><td>VCC (3.3V)</td><td>Power output</td></tr>
    <tr><td>3</td><td>UART1_TXD</td><td>UART Transmit</td></tr>
    <tr><td>4</td><td>UART1_RXD</td><td>UART Receive</td></tr>
  </tbody>
</table>
</div>

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr><th>Parameter</th><th>Value</th></tr>
  </thead>
  <tbody>
    <tr><td>Connector</td><td>J6, JST GH-1.25-4A (1.25mm pitch)</td></tr>
    <tr><td>UART</td><td>UART1</td></tr>
    <tr><td>Level Shifter</td><td>TXB0302 (1.8V &harr; 3.3V)</td></tr>
    <tr><td>Signal Level</td><td>3.3V</td></tr>
  </tbody>
</table>
</div>

## I2C {#i2c}

<p>The carrier board provides one I2C interface (I2C1) via a 4-pin JST GH-1.25 connector (J4). Signal levels are 3.3V, shifted from the module's 1.8V via a PCA9306 level shifter.</p>

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr><th>Pin</th><th>Signal</th><th>Description</th></tr>
  </thead>
  <tbody>
    <tr><td>1</td><td>GND</td><td>Ground</td></tr>
    <tr><td>2</td><td>VCC (3.3V)</td><td>Power output</td></tr>
    <tr><td>3</td><td>I2C1_SDA</td><td>I2C Data</td></tr>
    <tr><td>4</td><td>I2C1_SCL</td><td>I2C Clock</td></tr>
  </tbody>
</table>
</div>

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr><th>Parameter</th><th>Value</th></tr>
  </thead>
  <tbody>
    <tr><td>Connector</td><td>J4, JST GH-1.25-4A (1.25mm pitch)</td></tr>
    <tr><td>Bus</td><td>I2C1</td></tr>
    <tr><td>Level Shifter</td><td>PCA9306 (1.8V &harr; 3.3V)</td></tr>
    <tr><td>Signal Level</td><td>3.3V</td></tr>
  </tbody>
</table>
</div>

## GPIO / SPI {#gpio}

<p>The carrier board provides one SPI/GPIO interface via a 5-pin JST GH-1.25 connector (J10). The SPI0 bus signals are shifted from the module's 1.8V to 3.3V via a UM3304 level shifter.</p>

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr><th>Pin</th><th>Signal</th><th>Description</th></tr>
  </thead>
  <tbody>
    <tr><td>1</td><td>GND</td><td>Ground</td></tr>
    <tr><td>2</td><td>SPI0_SCK</td><td>SPI Clock</td></tr>
    <tr><td>3</td><td>SPI0_MOSI</td><td>SPI Master Out / Slave In</td></tr>
    <tr><td>4</td><td>SPI0_MISO</td><td>SPI Master In / Slave Out</td></tr>
    <tr><td>5</td><td>SPI0_CS0</td><td>SPI Chip Select 0</td></tr>
  </tbody>
</table>
</div>

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr><th>Parameter</th><th>Value</th></tr>
  </thead>
  <tbody>
    <tr><td>Connector</td><td>J10, JST GH-1.25-5A (1.25mm pitch)</td></tr>
    <tr><td>Bus</td><td>SPI0</td></tr>
    <tr><td>Level Shifter</td><td>UM3304 (1.8V &harr; 3.3V)</td></tr>
    <tr><td>Signal Level</td><td>3.3V</td></tr>
  </tbody>
</table>
</div>

## I2S {#i2s}

<p>The carrier board provides one I2S audio interface via a 6-pin JST GH-1.25 connector (U36). The I2S0 bus signals are shifted from the module's 1.8V to 3.3V via a UM3304 level shifter.</p>

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr><th>Pin</th><th>Signal</th><th>Description</th></tr>
  </thead>
  <tbody>
    <tr><td>1</td><td>GND</td><td>Ground</td></tr>
    <tr><td>2</td><td>VCC (3.3V)</td><td>Power output</td></tr>
    <tr><td>3</td><td>I2S0_SCLK</td><td>I2S Serial Clock</td></tr>
    <tr><td>4</td><td>I2S0_LRCK</td><td>I2S Left/Right Clock</td></tr>
    <tr><td>5</td><td>I2S0_SDIN</td><td>I2S Data In</td></tr>
    <tr><td>6</td><td>I2S0_SDOUT</td><td>I2S Data Out</td></tr>
  </tbody>
</table>
</div>

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr><th>Parameter</th><th>Value</th></tr>
  </thead>
  <tbody>
    <tr><td>Connector</td><td>U36, JST GH-1.25-6A (1.25mm pitch)</td></tr>
    <tr><td>Bus</td><td>I2S0</td></tr>
    <tr><td>Level Shifter</td><td>UM3304 (1.8V &harr; 3.3V)</td></tr>
    <tr><td>Signal Level</td><td>3.3V</td></tr>
  </tbody>
</table>
</div>

## Debug Port {#debug}

<p>The carrier board provides a debug UART port via a 4-pin JST GH-1.25 connector (J5). This provides access to UART2 for serial console debugging. Signal levels are 3.3V, shifted from the module's 1.8V via a TXB0302 level shifter.</p>

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr><th>Pin</th><th>Signal</th><th>Description</th></tr>
  </thead>
  <tbody>
    <tr><td>1</td><td>GND</td><td>Ground</td></tr>
    <tr><td>2</td><td>VCC (3.3V)</td><td>Power output</td></tr>
    <tr><td>3</td><td>UART2_TXD</td><td>UART Transmit (from board)</td></tr>
    <tr><td>4</td><td>UART2_RXD</td><td>UART Receive (to board)</td></tr>
  </tbody>
</table>
</div>

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr><th>Parameter</th><th>Value</th></tr>
  </thead>
  <tbody>
    <tr><td>Connector</td><td>J5, JST GH-1.25-4A (1.25mm pitch)</td></tr>
    <tr><td>UART</td><td>UART2</td></tr>
    <tr><td>Level Shifter</td><td>TXB0302 (1.8V &harr; 3.3V)</td></tr>
    <tr><td>Signal Level</td><td>3.3V</td></tr>
    <tr><td>Baud Rate</td><td>115200 (default)</td></tr>
  </tbody>
</table>
</div>

## M.2 Expansion {#m2-expansion}

<p>The carrier board provides two M.2 expansion slots for storage and wireless connectivity.</p>

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr><th>Slot</th><th>Reference</th><th>Key</th><th>Size</th><th>Interface</th><th>Usage</th></tr>
  </thead>
  <tbody>
    <tr><td>Slot 1</td><td>J21</td><td>Key M</td><td>2242</td><td>PCIe Gen4.0 x4</td><td>NVMe SSD (128 GB included)</td></tr>
    <tr><td>Slot 2</td><td>J43</td><td>Key E</td><td>2230</td><td>PCIe + USB 2.0</td><td>Wi-Fi / Bluetooth (included)</td></tr>
  </tbody>
</table>
</div>

<p>The M.2 Key M slot (J21) supports PCIe Gen4.0 x4 NVMe SSDs in the 2242 form factor. The M.2 Key E slot (J43) supports PCIe + USB 2.0 for Wi-Fi/Bluetooth modules in the 2230 form factor.</p>

## EEPROM {#eeprom}

<p>The carrier board includes a 2Kbit EEPROM (U16, FT24C02A) at I2C address 0x57, used for storing carrier board configuration and identification data.</p>

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr><th>Parameter</th><th>Value</th></tr>
  </thead>
  <tbody>
    <tr><td>IC</td><td>FT24C02A</td></tr>
    <tr><td>Capacity</td><td>2 Kbit (256 bytes)</td></tr>
    <tr><td>I2C Address</td><td>0x57</td></tr>
    <tr><td>Bus</td><td>I2C2 (shared with M.2 slots)</td></tr>
  </tbody>
</table>
</div>

## RTC {#rtc}

<p>1x RTC connector (2-pin) for real-time clock battery backup.</p>

## Fan Connectors {#fan}

<p>The carrier board provides two PWM fan connectors for flexible cooling options:</p>

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr><th>Connector</th><th>Reference</th><th>Voltage</th><th>Type</th><th>Pin Count</th></tr>
  </thead>
  <tbody>
    <tr><td>SOM Fan</td><td>J7</td><td>5V</td><td>PWM</td><td>4-pin</td></tr>
    <tr><td>SSD Fan</td><td>J22</td><td>12V</td><td>PWM</td><td>4-pin</td></tr>
  </tbody>
</table>
</div>

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr><th>Pin</th><th>Signal</th><th>Description</th></tr>
  </thead>
  <tbody>
    <tr><td>1</td><td>GND</td><td>Ground</td></tr>
    <tr><td>2</td><td>VCC</td><td>Power (5V or 12V)</td></tr>
    <tr><td>3</td><td>TACH</td><td>Tachometer (RPM feedback)</td></tr>
    <tr><td>4</td><td>PWM</td><td>PWM speed control</td></tr>
  </tbody>
</table>
</div>

<p>Both fan connectors use JST MTWF63 4-pin connectors (1.0mm pitch). The 12V fan power is generated by an onboard buck converter (SA22307) from the DC input, while the 5V fan is powered from the system 5V rail. Fan speed is controlled via PWM from the Jetson module.</p>

## LED Indicators {#led}

<p>The carrier board provides three LED indicators:</p>

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr><th>LED</th><th>Type</th><th>Color</th><th>Function</th></tr>
  </thead>
  <tbody>
    <tr><td>PWR</td><td>Single-color</td><td>Green</td><td>Power indicator (always on when powered)</td></tr>
    <tr><td>ACT</td><td>Single-color</td><td>Green</td><td>SSD activity indicator</td></tr>
    <tr><td>USR</td><td>RGB</td><td>Red/Green/Blue</td><td>User-defined RGB LED</td></tr>
  </tbody>
</table>
</div>

<p>The USR LED is an RGB LED (part: 12-23C/R6GHBHC-A01) with individual control of Red, Green, and Blue channels, allowing user-defined status indication.</p>

## Buttons {#buttons}

<p>The carrier board provides two buttons:</p>

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr><th>Button</th><th>Function</th></tr>
  </thead>
  <tbody>
    <tr><td>Recovery (SW1)</td><td>Force Recovery Mode - press while powering on to enter recovery mode for flashing</td></tr>
    <tr><td>Reset (SW2)</td><td>System Reset - press to reboot the system</td></tr>
  </tbody>
</table>
</div>

## Power Supply {#power}

<p>The reComputer Mini J401 v2 accepts 9-20 V DC input via an XT30 connector.</p>

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr><th>Parameter</th><th>Value</th></tr>
  </thead>
  <tbody>
    <tr><td>Input Voltage</td><td>9-20 V DC</td></tr>
    <tr><td>Connector</td><td>XT30</td></tr>
    <tr><td>Typical Power</td><td>10-40 W (module dependent)</td></tr>
  </tbody>
</table>
</div>

## Tech Support & Product Discussion

Thank you for choosing our products! We are here to provide you with different support to ensure that your experience with our products is as smooth as possible.

<div className="button_tech_support_container">
  <a href="https://forum.seeedstudio.com/" className="button_forum"></a>
  <a href="https://www.seeedstudio.com/contacts" className="button_email"></a>
</div>

<div className="button_tech_support_container">
  <a href="https://discord.gg/eWkprNDMU7" className="button_discord"></a>
  <a href="https://github.com/Seeed-Studio/wiki-documents/discussions/69" className="button_discussion"></a>
</div>

</div>