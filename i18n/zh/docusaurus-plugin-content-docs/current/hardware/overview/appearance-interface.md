---
title: 设备外观与接口说明
description: 介绍Indevolt设备外观结构、接口定义、按键操作及LED指示状态说明
---

# 设备外观与接口说明

请按设备型号查看对应的外观图、接口编号、开关操作和指示灯。

<nav className="appearance-series-nav" aria-label="按系列查看">

[BK1600 系列](#bk1600-系列)
[1200 系列](#1200-系列)
[2000 系列](#2000-系列)
[3000 系列](#3000-系列)
[3600 系列（待售）](#3600-系列待售)

</nav>

## BK1600 系列

适用型号为 BK1600、BK1600 Ultra。

<div className="appearance-port-layout">

<img src={require("./img/appearance-bk1600.png").default} alt="BK1600 系列外观及接口编号" width="520" />

| 序号 | 功能 |
| --- | --- |
| 1 | 船型开关 |
| 2 | 旋转开关 |
| 3 | 交流输出插座，用于在离网模式下为负载供电。 |
| 4 | 光伏输入口，支持两路光伏输入。 |
| 5 | 并网口 |
| 6 | LED指示灯 |
| 7 | 提手 |

</div>

**开关与按键**

将船型开关拨至 ON 后，转动旋钮选择并网模式（ON-GRID）或离网模式（PORTABLE）即可开机。旋钮转至 OFF 可关机，船型开关拨至 OFF 可强制关机。

### BK1600 面板指示灯

<img src={require("./img/bk1600-manual-led.png").default} alt="BK1600 面板上的 1–7 号指示灯" width="480" />

| 序号 | 名称 | 说明 |
| --- | --- | --- |
| 1 | 电量指示灯 | 每格代表 25% 电量，依次对应 0–25%、26–50%、51–75% 和 76–100%。充电时，当前电量对应的灯格循环闪烁。放电时，仅当前电量所在的一格闪烁。 |
| 2 | 光伏指示灯 | 常亮表示光伏正在充电，熄灭表示光伏未充电。 |
| 3 | 并网指示灯 | 常亮表示设备处于并网模式，熄灭表示设备未启动或处于离网模式。 |
| 4 | 交流插座指示灯 | 指示交流插座可用。离网模式下可接入负载，并网模式下可接入微型逆变器或备用负载。 |
| 5 | 电表指示灯 | 常亮表示电表已连接，熄灭表示连接失败，闪烁表示正在连接。 |
| 6 | 物联网（IoT）状态指示灯 | 常亮表示连接成功，熄灭或闪烁表示连接失败。 |
| 7 | 电源指示灯 | 绿灯常亮表示运行正常，红灯常亮表示设备故障，熄灭表示设备未启动。 |

## 1200 系列

适用型号为 SolidFlex 1200。

<div className="appearance-port-layout">

<img src={require("./img/led-1200-switch-diagram.png").default} alt="1200 系列外观及接口编号" width="520" />

| 序号 | 功能 |
| --- | --- |
| 1 | 开关机按钮 |
| 2 | 天线接口 |
| 3 | 光伏充电口 |
| 4 | 光伏充电口 |
| 5 | 光伏充电口 |
| 6 | 光伏充电口 |
| 7 | 并网口 |
| 8 | 备电口 |
| 9 | 支架固定孔 |
| 10 | 保护接地孔 |

</div>

**开关与按键**

关机时长按开关机按键 2 秒开机，指示灯亮起。开机时长按 2 秒关机，指示灯熄灭。

### 1200 系列开关指示灯

适用型号为 SolidFlex 1200。图中编号 **1** 为带状态指示灯的 **ON/OFF** 按键。

<div style={{ position: 'relative', width: '140px', maxWidth: '100%', aspectRatio: '125 / 222', overflow: 'hidden', marginBottom: '1rem' }}>
  <img src={require("./img/led-1200-switch-diagram.png").default} alt="1200 系列局部线稿，编号 1 指向 ON/OFF 按键" style={{ position: 'absolute', width: '760%', maxWidth: 'none', top: '-165.77%', left: '-165.6%', margin: 0 }} />
</div>

| 灯光 | 状态 |
| --- | --- |
| 绿灯常亮 | 正常开机 |
| 红灯常亮 | 设备故障 |
| 绿灯闪烁 | 固件升级中 |
| 熄灭 | 设备关机 |

## 2000 系列

适用型号为 SolidFlex 2000、PowerFlex 2000、SolidFlex 2000 Eco 和 PowerFlex 2000 Eco。图示为标准版主机。

<div className="appearance-port-layout">

<img src={require("./img/appearance.png").default} width="480"/>

| 序号 | 功能                                      |
| ---- | ----------------------------------------- |
| 1    | 运行状态LED                               |
| 2    | 开/关按键                                 |
| 3    | 无线模块                                  |
| 4    | MC4光伏输入接口1                          |
| 5    | MC4光伏输入接口2                          |
| 6    | MC4光伏输入接口3                          |
| 7    | MC4光伏输入接口4                          |
| 8    | 并网接口                                  |
| 9    | 备电接口                                  |
| 10   | 保护导体螺丝孔（保护导体截面积至少4 mm²） |
| 11   | 支架固定孔                                |

</div>

:::info
SolidFlex 2000 Eco 和 PowerFlex 2000 Eco 没有图中 4–7 号直流光伏输入口。其他接口位置请以所购设备的标识为准。
:::

**开关与按键**

| 操作 | 功能 |
| --- | --- |
| 关机状态下长按 2 秒 | 开机 |
| 开机状态下长按 2 秒 | 关机 |
| 开机状态下长按 10 秒 | 重置蓝牙和 Wi-Fi |

### 2000 系列 LED 示意（含 Eco）


| LED                                                                                         | 描述                      | 状态         |
| ------------------------------------------------------------------------------------------- | ------------------------- | ------------ |
| <div class="table-img-box"><img src={require("./img/led-starting.png").default} /></div>    | 蓝色LED从中心向上下点亮   | 启动中       |
| <div class="table-img-box"><img src={require("./img/led-charging.png").default} /></div>    | 绿色LED从当前电量向上点亮 | 充电中       |
| <div class="table-img-box"><img src={require("./img/led-discharging.png").default} /></div> | 蓝色LED从当前电量向下熄灭 | 放电中       |
| <div class="table-img-box"><img src={require("./img/led-iot-failure.png").default} /></div> | LED显示黄色               | IoT连接失败  |
| <div class="table-img-box"><img src={require("./img/led-fault.png").default} /></div>       | LED显示红色               | 故障         |
| <div class="table-img-box"><img src={require("./img/led-shutdown.png").default} /></div>    | 蓝色LED从两侧向中心点亮   | 关闭中       |
| <div class="table-img-box"><img src={require("./img/led-reset.png").default} /></div>       | 蓝色LED闪烁三次           | 设备重置成功 |

## 3000 系列

适用型号为 SolidFlex 3000 Hybrid、PowerFlex 3000 Hybrid、SolidFlex 3000 Hybrid Pro、SolidFlex 3000 AC、PowerFlex 3000 AC、SolidFlex 3000 AC Pro。

<div className="appearance-port-layout">

<img src={require("./img/appearance-3000.png").default} alt="3000 系列外观及接口编号" width="520" />

| 序号 | 功能 |
| --- | --- |
| 1 | LED工作状态指示灯 |
| 2 | 开关机按钮 |
| 3 | 无线模块 |
| 4 | 光伏充电口 |
| 5 | 光伏充电口 |
| 6 | 光伏充电口 |
| 7 | 光伏充电口 |
| 8 | 并网口 |
| 9 | 备电口 |
| 10 | 保护接地孔 |
| 11 | 支架固定孔 |
| 12 | LAN接口 |
| 13 | RS485接口 |

</div>

:::info
图示为 Hybrid 机型。AC 和 AC Pro 机型没有图中的 4–7 号直流光伏输入口，其他接口位置请以所购设备的标识为准。
:::

**开关与按键**

长按开关机按键 2 秒开机或关机，LED 灯条播放对应动画。

### 3000 系列 LED 示意

适用型号为 SolidFlex 3000 Hybrid、SolidFlex 3000 AC、PowerFlex 3000 Hybrid、PowerFlex 3000 AC、SolidFlex 3000 Hybrid Pro 和 SolidFlex 3000 AC Pro。图示机型为 SolidFlex 3000 Hybrid。

| LED | 状态 |
| --- | --- |
| <img src={require("./img/led-3000-start.png").default} alt="蓝灯由中间向两端亮起" width="160" /> | 启动中 |
| <img src={require("./img/led-3000-charge.png").default} alt="绿灯从当前电量位置向上显示" width="160" /> | 充电中 |
| <img src={require("./img/led-3000-discharge.png").default} alt="蓝色灯条从当前电量位置向下变化" width="160" /> | 放电中 |

## 3600 系列（待售）

### SolidFlex 3600 AC（待售）

<div className="appearance-port-layout">

<img src={require("./img/appearance-3600-ac.png").default} alt="SolidFlex 3600 AC（待售）外观及接口编号" width="520" />

| 序号 | 功能 |
| --- | --- |
| 1 | LED工作状态指示灯 |
| 2 | 开关机按钮 |
| 3 | LAN接口 |
| 4 | RS485接口 |
| 5 | 并网口 |
| 6 | PV-IN AC（交流耦合输入口） |
| 7 | 备电口 |
| 8 | 保护接地孔 |

</div>

**开关与按键**

长按开关机按键 2 秒开机或关机，设备完全关机后指示灯熄灭。

### SolidFlex 3600 AC LED 示意（待售）

| LED | 状态 | 显示方式 |
| --- | --- | --- |
| <img src={require("./img/led-3600-ac-start.png").default} alt="启动灯条示意" width="80" /> | 启动中 | 蓝灯由中心向两端点亮。 |
| <img src={require("./img/led-3600-ac-charge.png").default} alt="充电灯条示意" width="80" /> | 充电中 | 绿灯从当前电量向上点亮至满电刻度。 |
| <img src={require("./img/led-3600-ac-discharge.png").default} alt="放电灯条示意" width="80" /> | 放电中 | 蓝灯从当前电量向底部逐步熄灭。 |
| <img src={require("./img/led-3600-ac-shutdown.png").default} alt="关机灯条示意" width="80" /> | 关机中 | 蓝灯从两端向中心收拢熄灭。

#### 状态指示灯（待售）

<table>
  <thead>
    <tr>
      <th>指示灯</th>
      <th>状态</th>
      <th>含义</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowSpan={3}><div style={{display:'flex', flexDirection:'column', alignItems:'center', gap:'6px', textAlign:'center'}}><img src={require("./img/led-3600-wifi.png").default} alt="Wi-Fi/LAN 图标" width="56" /><span style={{fontSize:'0.85em'}}>Wi-Fi/LAN 状态灯</span></div></td>
      <td>常亮</td>
      <td>Wi-Fi 或 LAN 已连接</td>
    </tr>
    <tr>
      <td>熄灭</td>
      <td>未连接 Wi-Fi 或 LAN</td>
    </tr>
    <tr>
      <td>闪烁</td>
      <td>OTA 升级中</td>
    </tr>
    <tr>
      <td rowSpan={3}><div style={{display:'flex', flexDirection:'column', alignItems:'center', gap:'6px', textAlign:'center'}}><img src={require("./img/led-3600-grid.png").default} alt="并网图标" width="56" /><span style={{fontSize:'0.85em'}}>并网状态灯</span></div></td>
      <td>常亮</td>
      <td>已并网</td>
    </tr>
    <tr>
      <td>熄灭</td>
      <td>未并网</td>
    </tr>
    <tr>
      <td>闪烁</td>
      <td>电网故障</td>
    </tr>
    <tr>
      <td rowSpan={3}><div style={{display:'flex', flexDirection:'column', alignItems:'center', gap:'6px', textAlign:'center'}}><img src={require("./img/led-3600-backup.png").default} alt="备电/PV-IN AC 图标" width="56" /><span style={{fontSize:'0.85em'}}>备电/PV-IN AC 状态灯</span></div></td>
      <td>常亮</td>
      <td>运行正常</td>
    </tr>
    <tr>
      <td>熄灭</td>
      <td>未连接或未启用</td>
    </tr>
    <tr>
      <td>闪烁</td>
      <td>输出/输入故障</td>
    </tr>
    <tr>
      <td rowSpan={2}><div style={{display:'flex', flexDirection:'column', alignItems:'center', gap:'6px', textAlign:'center'}}><img src={require("./img/led-3600-meter.png").default} alt="电表/CT 图标" width="56" /><span style={{fontSize:'0.85em'}}>电表/CT 状态灯</span></div></td>
      <td>常亮</td>
      <td>电表/CT 已连接</td>
    </tr>
    <tr>
      <td>熄灭</td>
      <td>未连接电表/CT</td>
    </tr>
  </tbody>
</table>

### 其他 3600 系列型号（待售）

SolidFlex 3600、PowerFlex 3600、PowerFlex 3600 Pro 和 SolidFlex 3600 Pro 的外观及接口图待确认。

请按对应型号的操作说明操作。
