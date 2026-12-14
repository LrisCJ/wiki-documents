---
draft: true
description: reComputer Mini J401 v2 硬件与接口使用
title: reComputer Mini J401 v2 硬件与接口使用
keywords:
  - reComputer Mini
  - J401
  - v2
  - 硬件
  - 接口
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

# reComputer Mini J401 v2 硬件与接口使用

<JetsonProductDocNav {...miniJ40V2DocNav} />

<div className="jetson-product-page">

<p>本 Wiki 介绍 reComputer Mini J401 v2 上的各种硬件接口和连接器，并说明如何使用它们来扩展您的项目。载板在 63 x 95 x 56 mm 的紧凑外形中提供 MIPI-CSI 摄像头输入、CAN 总线、UART、I2C、GPIO、I2S、HDMI 2.1、USB 3.2 和千兆以太网接口。</p>

## 硬件概览

<!-- TODO: Add hardware overview images -->

<div className="jetson-product-hardware-gallery">
  <figure>
    <img src="TBD" alt="TBD" />
    <figcaption>TBD</figcaption>
  </figure>
</div>

## 载板规格

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr>
      <th colSpan={2}>类别</th>
      <th>规格</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowSpan={12}>I/O 接口</td>
      <td>以太网</td>
      <td>1x RJ45 千兆以太网</td>
    </tr>
    <tr>
      <td>USB</td>
      <td>2x USB 3.2 Type-A (10 Gbps) + 1x USB 3.0 Type-C（恢复/设备模式）</td>
    </tr>
    <tr>
      <td>摄像头</td>
      <td>2x MIPI-CSI（4 通道 22 针）</td>
    </tr>
    <tr>
      <td>显示</td>
      <td>1x HDMI 2.1</td>
    </tr>
    <tr>
      <td>CAN</td>
      <td>1x CAN FD（4 针，JST GH-1.25）</td>
    </tr>
    <tr>
      <td>调试</td>
      <td>1x 调试 UART（4 针，JST GH-1.25）</td>
    </tr>
    <tr>
      <td>I2C</td>
      <td>1x I2C（4 针，JST GH-1.25）</td>
    </tr>
    <tr>
      <td>UART</td>
      <td>1x UART（4 针，JST GH-1.25）</td>
    </tr>
    <tr>
      <td>GPIO</td>
      <td>1x SPI/GPIO（5 针，JST GH-1.25）</td>
    </tr>
    <tr>
      <td>I2S</td>
      <td>1x I2S（6 针，JST GH-1.25）</td>
    </tr>
    <tr>
      <td>风扇</td>
      <td>1x 12V PWM 风扇（4 针）+ 1x 5V PWM 风扇（4 针）</td>
    </tr>
    <tr>
      <td>RTC</td>
      <td>1x RTC（2 针）</td>
    </tr>
    <tr>
      <td rowSpan={2}>扩展</td>
      <td>M.2 Key M</td>
      <td>1x M.2 Key M (2242) PCIe Gen4.0 x4 NVMe SSD - 128 GB（标配）</td>
    </tr>
    <tr>
      <td>M.2 Key E</td>
      <td>1x M.2 Key E (2230) PCIe + USB Wi-Fi / 蓝牙模块（标配）</td>
    </tr>
    <tr>
      <td colSpan={2}>EEPROM</td>
      <td>1x EEPROM（2Kbit, FT24C02A, I2C 地址 0x57）— 载板配置 EEPROM</td>
    </tr>
    <tr>
      <td rowSpan={2}>按钮</td>
      <td>复位</td>
      <td>1x 复位按钮</td>
    </tr>
    <tr>
      <td>恢复</td>
      <td>1x 恢复按钮</td>
    </tr>
    <tr>
      <td>电源</td>
      <td>输入</td>
      <td>9-20 V DC，XT30 接口</td>
    </tr>
    <tr>
      <td colSpan={2}>LED</td>
      <td>3x LED（PWR / ACT / RGB USR）</td>
    </tr>
    <tr>
      <td colSpan={2}>尺寸（宽 x 深 x 高）</td>
      <td>63 mm x 95 mm x 56 mm</td>
    </tr>
    <tr>
      <td colSpan={2}>重量</td>
      <td>380 g</td>
    </tr>
    <tr>
      <td colSpan={2}>安装方式</td>
      <td>桌面、DIN 导轨</td>
    </tr>
  </tbody>
</table>
</div>

## 以太网 {#ethernet}

<p>载板提供一个 RJ45 千兆以太网口，带有集成 ESD 保护和网络变压器。</p>

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr><th>参数</th><th>值</th></tr>
  </thead>
  <tbody>
    <tr><td>连接器</td><td>RJ45（集成网络变压器）</td></tr>
    <tr><td>速率</td><td>10/100/1000 Mbps</td></tr>
    <tr><td>ESD 保护</td><td>TPD4E02B04</td></tr>
  </tbody>
</table>
</div>

## USB {#usb}

<p>reComputer Mini J401 v2 提供三个 USB 接口：</p>

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr><th>接口</th><th>类型</th><th>速率</th><th>功能</th></tr>
  </thead>
  <tbody>
    <tr><td>USB 1</td><td>USB 3.2 Type-A</td><td>10 Gbps</td><td>数据</td></tr>
    <tr><td>USB 2</td><td>USB 3.2 Type-A</td><td>10 Gbps</td><td>数据</td></tr>
    <tr><td>USB 3</td><td>USB 3.0 Type-C</td><td>5 Gbps</td><td>恢复/设备模式</td></tr>
  </tbody>
</table>
</div>

<p>USB Type-C 接口通过 HD3SS3220RNHR USB-C 控制器支持 DRP（双角色端口），该控制器处理 CC 检测和 USB 2.0 / SuperSignal 多路复用。此接口用于强制恢复模式刷写。</p>

## MIPI-CSI 摄像头 {#camera}

<p>载板提供 2 个 MIPI-CSI 连接器用于摄像头输入，每个支持 4 通道 MIPI CSI-2 接口。</p>

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr><th>连接器</th><th>位号</th><th>类型</th><th>通道数</th></tr>
  </thead>
  <tbody>
    <tr><td>CSI-0</td><td>J11</td><td>22 针 0.5mm FPC (MTFP65-822SWN-19A72)</td><td>4 通道</td></tr>
    <tr><td>CSI-1</td><td>J13</td><td>22 针 0.5mm FPC (MTFP65-822SWN-19A72)</td><td>4 通道</td></tr>
  </tbody>
</table>
</div>

<!-- TODO: Add MIPI-CSI pinout diagram -->

<div className="jetson-product-hardware-gallery">
  <figure>
    <img src="TBD" alt="MIPI-CSI 引脚定义" />
    <figcaption>MIPI-CSI 引脚定义 - TBD</figcaption>
  </figure>
</div>

## HDMI 2.1 {#hdmi}

<p>1x HDMI 2.1 输出，用于外接显示器。最大分辨率取决于 Jetson 模块：</p>

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr><th>模块</th><th>最大分辨率</th></tr>
  </thead>
  <tbody>
    <tr><td>Orin NX 16GB (J4012 v2)</td><td>4K @ 60Hz</td></tr>
    <tr><td>Orin Nano 8GB (J3011 v2)</td><td>4K @ 30Hz</td></tr>
  </tbody>
</table>
</div>

## CAN 总线 {#can}

<p>载板通过 4 针 JST GH-1.25 连接器（J8）提供一个 CAN FD 总线接口。CAN 收发器为 TJA1042T/3，支持 CAN FD 并带有可切换的 120&Omega; 终端电阻。</p>

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr><th>引脚</th><th>信号</th><th>描述</th></tr>
  </thead>
  <tbody>
    <tr><td>1</td><td>CAN_H</td><td>CAN High</td></tr>
    <tr><td>2</td><td>CAN_L</td><td>CAN Low</td></tr>
    <tr><td>3</td><td>GND</td><td>地</td></tr>
    <tr><td>4</td><td>VCC (5V)</td><td>CAN 总线电源（5V）</td></tr>
  </tbody>
</table>
</div>

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr><th>参数</th><th>值</th></tr>
  </thead>
  <tbody>
    <tr><td>连接器</td><td>J8, JST GH-1.25-4A（1.25mm 间距）</td></tr>
    <tr><td>收发器</td><td>TJA1042T/3 (CAN FD)</td></tr>
    <tr><td>终端电阻</td><td>120&Omega; 可切换 (CAN_120R_EN)</td></tr>
    <tr><td>待机模式</td><td>支持 (CAN_STBY)</td></tr>
    <tr><td>供电</td><td>5V (VDD_5V_CAN)</td></tr>
  </tbody>
</table>
</div>

## UART {#uart}

<p>载板通过 4 针 JST GH-1.25 连接器（J6）提供一个 UART 接口（UART1）。信号电平为 3.3V，通过 TXB0302 电平转换器从模块的 1.8V 转换而来。</p>

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr><th>引脚</th><th>信号</th><th>描述</th></tr>
  </thead>
  <tbody>
    <tr><td>1</td><td>GND</td><td>地</td></tr>
    <tr><td>2</td><td>VCC (3.3V)</td><td>电源输出</td></tr>
    <tr><td>3</td><td>UART1_TXD</td><td>UART 发送</td></tr>
    <tr><td>4</td><td>UART1_RXD</td><td>UART 接收</td></tr>
  </tbody>
</table>
</div>

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr><th>参数</th><th>值</th></tr>
  </thead>
  <tbody>
    <tr><td>连接器</td><td>J6, JST GH-1.25-4A（1.25mm 间距）</td></tr>
    <tr><td>UART</td><td>UART1</td></tr>
    <tr><td>电平转换器</td><td>TXB0302 (1.8V &harr; 3.3V)</td></tr>
    <tr><td>信号电平</td><td>3.3V</td></tr>
  </tbody>
</table>
</div>

## I2C {#i2c}

<p>载板通过 4 针 JST GH-1.25 连接器（J4）提供一个 I2C 接口（I2C1）。信号电平为 3.3V，通过 PCA9306 电平转换器从模块的 1.8V 转换而来。</p>

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr><th>引脚</th><th>信号</th><th>描述</th></tr>
  </thead>
  <tbody>
    <tr><td>1</td><td>GND</td><td>地</td></tr>
    <tr><td>2</td><td>VCC (3.3V)</td><td>电源输出</td></tr>
    <tr><td>3</td><td>I2C1_SDA</td><td>I2C 数据</td></tr>
    <tr><td>4</td><td>I2C1_SCL</td><td>I2C 时钟</td></tr>
  </tbody>
</table>
</div>

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr><th>参数</th><th>值</th></tr>
  </thead>
  <tbody>
    <tr><td>连接器</td><td>J4, JST GH-1.25-4A（1.25mm 间距）</td></tr>
    <tr><td>总线</td><td>I2C1</td></tr>
    <tr><td>电平转换器</td><td>PCA9306 (1.8V &harr; 3.3V)</td></tr>
    <tr><td>信号电平</td><td>3.3V</td></tr>
  </tbody>
</table>
</div>

## GPIO / SPI {#gpio}

<p>载板通过 5 针 JST GH-1.25 连接器（J10）提供一个 SPI/GPIO 接口。SPI0 总线信号通过 UM3304 电平转换器从模块的 1.8V 转换为 3.3V。</p>

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr><th>引脚</th><th>信号</th><th>描述</th></tr>
  </thead>
  <tbody>
    <tr><td>1</td><td>GND</td><td>地</td></tr>
    <tr><td>2</td><td>SPI0_SCK</td><td>SPI 时钟</td></tr>
    <tr><td>3</td><td>SPI0_MOSI</td><td>SPI 主出从入</td></tr>
    <tr><td>4</td><td>SPI0_MISO</td><td>SPI 主入从出</td></tr>
    <tr><td>5</td><td>SPI0_CS0</td><td>SPI 片选 0</td></tr>
  </tbody>
</table>
</div>

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr><th>参数</th><th>值</th></tr>
  </thead>
  <tbody>
    <tr><td>连接器</td><td>J10, JST GH-1.25-5A（1.25mm 间距）</td></tr>
    <tr><td>总线</td><td>SPI0</td></tr>
    <tr><td>电平转换器</td><td>UM3304 (1.8V &harr; 3.3V)</td></tr>
    <tr><td>信号电平</td><td>3.3V</td></tr>
  </tbody>
</table>
</div>

## I2S {#i2s}

<p>载板通过 6 针 JST GH-1.25 连接器（U36）提供一个 I2S 音频接口。I2S0 总线信号通过 UM3304 电平转换器从模块的 1.8V 转换为 3.3V。</p>

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr><th>引脚</th><th>信号</th><th>描述</th></tr>
  </thead>
  <tbody>
    <tr><td>1</td><td>GND</td><td>地</td></tr>
    <tr><td>2</td><td>VCC (3.3V)</td><td>电源输出</td></tr>
    <tr><td>3</td><td>I2S0_SCLK</td><td>I2S 串行时钟</td></tr>
    <tr><td>4</td><td>I2S0_LRCK</td><td>I2S 左右声道时钟</td></tr>
    <tr><td>5</td><td>I2S0_SDIN</td><td>I2S 数据输入</td></tr>
    <tr><td>6</td><td>I2S0_SDOUT</td><td>I2S 数据输出</td></tr>
  </tbody>
</table>
</div>

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr><th>参数</th><th>值</th></tr>
  </thead>
  <tbody>
    <tr><td>连接器</td><td>U36, JST GH-1.25-6A（1.25mm 间距）</td></tr>
    <tr><td>总线</td><td>I2S0</td></tr>
    <tr><td>电平转换器</td><td>UM3304 (1.8V &harr; 3.3V)</td></tr>
    <tr><td>信号电平</td><td>3.3V</td></tr>
  </tbody>
</table>
</div>

## 调试接口 {#debug}

<p>载板通过 4 针 JST GH-1.25 连接器（J5）提供调试 UART 端口，用于访问 UART2 串行控制台调试。信号电平为 3.3V，通过 TXB0302 电平转换器从模块的 1.8V 转换而来。</p>

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr><th>引脚</th><th>信号</th><th>描述</th></tr>
  </thead>
  <tbody>
    <tr><td>1</td><td>GND</td><td>地</td></tr>
    <tr><td>2</td><td>VCC (3.3V)</td><td>电源输出</td></tr>
    <tr><td>3</td><td>UART2_TXD</td><td>UART 发送（板载输出）</td></tr>
    <tr><td>4</td><td>UART2_RXD</td><td>UART 接收（输入到板）</td></tr>
  </tbody>
</table>
</div>

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr><th>参数</th><th>值</th></tr>
  </thead>
  <tbody>
    <tr><td>连接器</td><td>J5, JST GH-1.25-4A（1.25mm 间距）</td></tr>
    <tr><td>UART</td><td>UART2</td></tr>
    <tr><td>电平转换器</td><td>TXB0302 (1.8V &harr; 3.3V)</td></tr>
    <tr><td>信号电平</td><td>3.3V</td></tr>
    <tr><td>波特率</td><td>115200（默认）</td></tr>
  </tbody>
</table>
</div>

## M.2 扩展 {#m2-expansion}

<p>载板提供两个 M.2 扩展插槽，用于存储和无线连接。</p>

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr><th>插槽</th><th>位号</th><th>Key</th><th>尺寸</th><th>接口</th><th>用途</th></tr>
  </thead>
  <tbody>
    <tr><td>插槽 1</td><td>J21</td><td>Key M</td><td>2242</td><td>PCIe Gen4.0 x4</td><td>NVMe SSD（128 GB 标配）</td></tr>
    <tr><td>插槽 2</td><td>J43</td><td>Key E</td><td>2230</td><td>PCIe + USB 2.0</td><td>Wi-Fi / 蓝牙（标配）</td></tr>
  </tbody>
</table>
</div>

<p>M.2 Key M 插槽（J21）支持 2242 外形的 PCIe Gen4.0 x4 NVMe SSD。M.2 Key E 插槽（J43）支持 2230 外形的 PCIe + USB 2.0 Wi-Fi/蓝牙模块。</p>

## EEPROM {#eeprom}

<p>载板包含一个 2Kbit EEPROM（U16, FT24C02A），I2C 地址为 0x57，用于存储载板配置和识别数据。</p>

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr><th>参数</th><th>值</th></tr>
  </thead>
  <tbody>
    <tr><td>芯片</td><td>FT24C02A</td></tr>
    <tr><td>容量</td><td>2 Kbit（256 字节）</td></tr>
    <tr><td>I2C 地址</td><td>0x57</td></tr>
    <tr><td>总线</td><td>I2C2（与 M.2 插槽共享）</td></tr>
  </tbody>
</table>
</div>

## RTC {#rtc}

<p>1x RTC 连接器（2 针），用于实时时钟电池备份。</p>

## 风扇接口 {#fan}

<p>载板提供两个 PWM 风扇接口，支持灵活的散热方案：</p>

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr><th>连接器</th><th>位号</th><th>电压</th><th>类型</th><th>引脚数</th></tr>
  </thead>
  <tbody>
    <tr><td>SOM 风扇</td><td>J7</td><td>5V</td><td>PWM</td><td>4 针</td></tr>
    <tr><td>SSD 风扇</td><td>J22</td><td>12V</td><td>PWM</td><td>4 针</td></tr>
  </tbody>
</table>
</div>

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr><th>引脚</th><th>信号</th><th>描述</th></tr>
  </thead>
  <tbody>
    <tr><td>1</td><td>GND</td><td>地</td></tr>
    <tr><td>2</td><td>VCC</td><td>电源（5V 或 12V）</td></tr>
    <tr><td>3</td><td>TACH</td><td>转速计（RPM 反馈）</td></tr>
    <tr><td>4</td><td>PWM</td><td>PWM 转速控制</td></tr>
  </tbody>
</table>
</div>

<p>两个风扇接口均使用 JST MTWF63 4 针连接器（1.0mm 间距）。12V 风扇电源由板载降压转换器（SA22307）从 DC 输入生成，5V 风扇由系统 5V 电源供电。风扇转速通过 Jetson 模块的 PWM 控制。</p>

## LED 指示灯 {#led}

<p>载板提供三个 LED 指示灯：</p>

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr><th>LED</th><th>类型</th><th>颜色</th><th>功能</th></tr>
  </thead>
  <tbody>
    <tr><td>PWR</td><td>单色</td><td>绿色</td><td>电源指示灯（通电时常亮）</td></tr>
    <tr><td>ACT</td><td>单色</td><td>绿色</td><td>SSD 活动指示灯</td></tr>
    <tr><td>USR</td><td>RGB</td><td>红/绿/蓝</td><td>用户定义 RGB LED</td></tr>
  </tbody>
</table>
</div>

<p>USR LED 为 RGB LED（型号：12-23C/R6GHBHC-A01），可独立控制红、绿、蓝三个通道，实现用户自定义状态指示。</p>

## 按钮 {#buttons}

<p>载板提供两个按钮：</p>

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr><th>按钮</th><th>功能</th></tr>
  </thead>
  <tbody>
    <tr><td>Recovery (SW1)</td><td>强制恢复模式 - 上电时按住进入恢复模式用于刷写</td></tr>
    <tr><td>Reset (SW2)</td><td>系统复位 - 按下重启系统</td></tr>
  </tbody>
</table>
</div>

## 电源 {#power}

<p>reComputer Mini J401 v2 通过 XT30 接口接受 9-20 V DC 输入。</p>

<div className="jetson-product-table-wrap">
<table>
  <thead>
    <tr><th>参数</th><th>值</th></tr>
  </thead>
  <tbody>
    <tr><td>输入电压</td><td>9-20 V DC</td></tr>
    <tr><td>连接器</td><td>XT30</td></tr>
    <tr><td>典型功耗</td><td>10-40 W（���决于模块）</td></tr>
  </tbody>
</table>
</div>

## 技术支持与产品讨论

感谢您选择我们的产品！我们为您提供多种支持方式，确保您在使用我们的产品时获得流畅的体验。

<div className="button_tech_support_container">
  <a href="https://forum.seeedstudio.com/" className="button_forum"></a>
  <a href="https://www.seeedstudio.com/contacts" className="button_email"></a>
</div>

<div className="button_tech_support_container">
  <a href="https://discord.gg/eWkprNDMU7" className="button_discord"></a>
  <a href="https://github.com/Seeed-Studio/wiki-documents/discussions/69" className="button_discussion"></a>
</div>

</div>
