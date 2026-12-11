---
title: 开机与关机
description: 按型号查看 INDEVOLT 储能主机的开机和关机方法
---

# 开机与关机

先确认主机型号，再按下图找到开关或按键。

## 开机操作

### BK1600 系列

BK1600、BK1600 Ultra 使用 **1 号船型开关**和 **2 号旋转开关**开机。将 1 号船型开关拨到 ON 位置，再转动 2 号旋转开关选择并网模式或便携模式。

<img src={require("../overview/img/switch-only-bk1600.png").default} alt="BK1600 系列面板，1 号为船型开关，2 号为旋转开关" className="power-switch-single" />

### 使用 ON/OFF 按键的型号

SolidFlex 1200、2000 系列（含 Eco）、3000 系列及 SolidFlex 3600 AC（待售）可按下表选择适用的开机方式。

| 开机方式 | 操作条件 | 说明 |
| --- | --- | --- |
| 光伏唤醒 | 支持光伏唤醒的型号，且太阳能板直连主机的直流 PV 输入 | PV 电压超过预设唤醒阈值后，设备自动启动。 |
| 电网唤醒 | 接入电网输入 | 设备连接到公用电网后自动启动。 |
| 手动启动 | 按 ON/OFF 按键 | 在关机状态下长按按键 2 秒后松开，由电池启动。 |

:::note

- **Eco 和 AC 机型不支持太阳能板直连（直流 PV 输入），因此不支持光伏唤醒。**
- 光伏和电网均未接入时，可使用手动启动。

:::

在关机状态下，找到下图标注的 ON/OFF 按键，长按 2 秒后松开。

<div className="power-switch-diagrams">
  <figure id="power-button-1200">
    <img src={require("../overview/img/switch-only-1200.png").default} alt="1200 系列外观图，1 号为 ON/OFF 按键" />
    <figcaption>1200 系列 · 1 号</figcaption>
  </figure>
  <figure id="power-button-2000">
    <img src={require("../overview/img/switch-only-2000.png").default} alt="2000 系列外观图，2 号为 ON/OFF 按键" />
    <figcaption>2000 系列（含 Eco）· 2 号</figcaption>
  </figure>
  <figure id="power-button-3000">
    <img src={require("../overview/img/switch-only-3000.png").default} alt="3000 系列外观图，2 号为 ON/OFF 按键" />
    <figcaption>3000 系列 · 2 号</figcaption>
  </figure>
  <figure id="power-button-3600-ac">
    <img src={require("../overview/img/switch-only-3600-ac.png").default} alt="SolidFlex 3600 AC 外观图，2 号为开关机按键" />
    <figcaption>SolidFlex 3600 AC（待售）· 2 号</figcaption>
  </figure>
</div>

## 关机操作

### 何时关机

遇到以下情况，建议关机。

- 需要维护、清洁设备或进行接线操作
- 计划长时间不使用系统
- 需要安全断开外部电源

### 按型号关机

#### BK1600 / BK1600 Ultra

1. 将上图的 **2 号旋转开关**从 **ON-GRID**（并网）或 **PORTABLE**（便携）转到中间的 **OFF**（关机）挡。
2. 确认电源指示灯熄灭。如需强制关机或禁止设备通过旋钮重新启动，把 **1 号船型开关**拨到 **OFF**。

#### 1200、2000（含 Eco）和 3000 系列

1. 根据下表断开设备上已接入的输入（如有）。

   | 主机型号 | 关机前需断开的输入（如已接入） |
   | --- | --- |
   | SolidFlex 1200 | 电网、直连光伏、交流耦合逆变器 |
   | SolidFlex 2000 | 电网、直连光伏、交流耦合逆变器 |
   | PowerFlex 2000 | 电网、直连光伏、交流耦合逆变器 |
   | SolidFlex 2000 Eco | 电网、交流耦合逆变器 |
   | PowerFlex 2000 Eco | 电网、交流耦合逆变器 |
   | SolidFlex 3000 Hybrid | 电网、直连光伏、交流耦合逆变器 |
   | PowerFlex 3000 Hybrid | 电网、直连光伏、交流耦合逆变器 |
   | SolidFlex 3000 Hybrid Pro | 电网、直连光伏、交流耦合逆变器 |
   | SolidFlex 3000 AC | 电网、交流耦合逆变器 |
   | PowerFlex 3000 AC | 电网、交流耦合逆变器 |
   | SolidFlex 3000 AC Pro | 电网、交流耦合逆变器 |

   直连光伏指接到主机直流 PV 输入口的太阳能板。交流耦合逆变器指直接接到主机备电接口（Backup）的逆变器。

2. 所有输入断开后，等待 **至少 20 秒**，让设备识别外部供电已断开。
3. 长按对应的 **ON/OFF** 按键 **2 秒**后松开，等待关机灯效结束、状态指示灯全部熄灭。

#### 3600 系列

**SolidFlex 3600 AC** 使用 2 号 ON/OFF 按键。关机前需隔离并网端口的电网输入，以及 **PV-IN AC** 或离网插座上实际接入的交流耦合逆变器。若扩展电池接有光伏，也需隔离该路输入。完整关机时序仍待确认。

SolidFlex 3600、SolidFlex 3600 Pro、PowerFlex 3600 和 PowerFlex 3600 Pro 的关机流程待确认。

## 确认设备状态

操作后，按对应型号的 [指示灯说明](../overview/appearance-interface.md)确认设备状态。

:::info

- 开机或关机过程中，请勿连续或反复按压电源按键。
- 维护、清洁或接线前，确认设备已停止运行，并隔离所有已接入的电网、光伏和交流耦合电源。固定接线的隔离和验电由合格电工执行，光伏连接器禁止带载插拔。
- BK1600 和 BK1600 Ultra 关机并隔离外部电源后，至少等待 **10 分钟**再接触逆变器。
- 长时间停用时，关机并隔离所有外部输入，避免设备被电网或光伏重新唤醒。

:::
