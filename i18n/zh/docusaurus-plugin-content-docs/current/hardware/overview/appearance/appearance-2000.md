---
title: 2000 系列
description: SolidFlex / PowerFlex 2000（含 Eco）的外观结构、接口编号、按键操作和 LED 状态说明
---

适用型号为 SolidFlex 2000、PowerFlex 2000、SolidFlex 2000 Eco 和 PowerFlex 2000 Eco。图示为标准版主机。

<div className="appearance-port-layout">

<img src={require("../img/appearance.png").default} width="480"/>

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

### LED 示意（含 Eco）

| LED                                                                                         | 描述                      | 状态         |
| ------------------------------------------------------------------------------------------- | ------------------------- | ------------ |
| <div class="table-img-box"><img src={require("../img/led-starting.png").default} /></div>    | 蓝色LED从中心向上下点亮   | 启动中       |
| <div class="table-img-box"><img src={require("../img/led-charging.png").default} /></div>    | 绿色LED从当前电量向上点亮 | 充电中       |
| <div class="table-img-box"><img src={require("../img/led-discharging.png").default} /></div> | 蓝色LED从当前电量向下熄灭 | 放电中       |
| <div class="table-img-box"><img src={require("../img/led-iot-failure.png").default} /></div> | LED显示黄色               | IoT连接失败  |
| <div class="table-img-box"><img src={require("../img/led-fault.png").default} /></div>       | LED显示红色               | 故障         |
| <div class="table-img-box"><img src={require("../img/led-shutdown.png").default} /></div>    | 蓝色LED从两侧向中心点亮   | 关闭中       |
| <div class="table-img-box"><img src={require("../img/led-reset.png").default} /></div>       | 蓝色LED闪烁三次           | 设备重置成功 |
