---
title: 3600 系列（待售）
description: SolidFlex 3600 AC 等 3600 系列机型的外观结构、接口编号、按键操作和 LED 状态说明
---

### SolidFlex 3600 AC（待售）

<div className="appearance-port-layout">

<img src={require("../img/appearance-3600-ac.png").default} alt="SolidFlex 3600 AC（待售）外观及接口编号" width="520" />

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
| <img src={require("../img/led-3600-ac-start.png").default} alt="启动灯条示意" width="80" /> | 启动中 | 蓝灯由中心向两端点亮。 |
| <img src={require("../img/led-3600-ac-charge.png").default} alt="充电灯条示意" width="80" /> | 充电中 | 绿灯从当前电量向上点亮至满电刻度。 |
| <img src={require("../img/led-3600-ac-discharge.png").default} alt="放电灯条示意" width="80" /> | 放电中 | 蓝灯从当前电量向底部逐步熄灭。 |
| <img src={require("../img/led-3600-ac-shutdown.png").default} alt="关机灯条示意" width="80" /> | 关机中 | 蓝灯从两端向中心收拢熄灭。 |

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
      <td rowSpan={3}><div style={{display:'flex', flexDirection:'column', alignItems:'center', gap:'6px', textAlign:'center'}}><img src={require("../img/led-3600-wifi.png").default} alt="Wi-Fi/LAN 图标" width="56" /><span style={{fontSize:'0.85em'}}>Wi-Fi/LAN 状态灯</span></div></td>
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
      <td rowSpan={3}><div style={{display:'flex', flexDirection:'column', alignItems:'center', gap:'6px', textAlign:'center'}}><img src={require("../img/led-3600-grid.png").default} alt="并网图标" width="56" /><span style={{fontSize:'0.85em'}}>并网状态灯</span></div></td>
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
      <td rowSpan={3}><div style={{display:'flex', flexDirection:'column', alignItems:'center', gap:'6px', textAlign:'center'}}><img src={require("../img/led-3600-backup.png").default} alt="备电/PV-IN AC 图标" width="56" /><span style={{fontSize:'0.85em'}}>备电/PV-IN AC 状态灯</span></div></td>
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
      <td rowSpan={2}><div style={{display:'flex', flexDirection:'column', alignItems:'center', gap:'6px', textAlign:'center'}}><img src={require("../img/led-3600-meter.png").default} alt="电表/CT 图标" width="56" /><span style={{fontSize:'0.85em'}}>电表/CT 状态灯</span></div></td>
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
