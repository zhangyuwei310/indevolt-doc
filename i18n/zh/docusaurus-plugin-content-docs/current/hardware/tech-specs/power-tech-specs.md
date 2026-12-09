---
title: 主机技术参数
description: 深入了解 Indevolt 微型储能主机的详细技术参数与核心性能一览。
---

# 主机技术参数

## BK1600 系列

<details className="spec-details">
<summary>查看技术参数</summary>

<table>
<thead>
  <tr>
    <th colspan="2">型号</th>
    <th>BK1600</th>
    <th>BK1600 Ultra</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td colspan="4" style={{ textAlign: 'center' }}><strong>系统输入特性-AC并网</strong></td>
  </tr>
  <tr>
    <td rowspan="7">AC 输出－并网</td>
    <td>输出制式</td>
    <td colspan="2">230V AC单相，L/N两线制<br />设备并网侧grid端子，插座侧标准欧规插头</td>
  </tr>
  <tr>
    <td>输出额定电压</td>
    <td colspan="2">230V</td>
  </tr>
  <tr>
    <td>输出电压范围</td>
    <td colspan="2">184-253V</td>
  </tr>
  <tr>
    <td>输出额定电流</td>
    <td colspan="2">3.5A</td>
  </tr>
  <tr>
    <td>输出最大电流</td>
    <td colspan="2">4A</td>
  </tr>
  <tr>
    <td>输出频率</td>
    <td colspan="2">50Hz</td>
  </tr>
  <tr>
    <td>额定输出功率</td>
    <td colspan="2">800W</td>
  </tr>
  <tr>
    <td rowspan="6">AC输入</td>
    <td>输入额定电压</td>
    <td colspan="2">220V/230V/240V</td>
  </tr>
  <tr>
    <td>输入电压范围</td>
    <td colspan="2">184-253V</td>
  </tr>
  <tr>
    <td>输入额定电流</td>
    <td colspan="2">5.2A</td>
  </tr>
  <tr>
    <td>输入频率</td>
    <td colspan="2">50Hz</td>
  </tr>
  <tr>
    <td>输入最大电流</td>
    <td colspan="2">6.5A</td>
  </tr>
  <tr>
    <td>输入额定功率</td>
    <td>800W(可开启快充模式:1200W)</td>
    <td>800W(最大1200W)</td>
  </tr>
  <tr>
    <td rowspan="5">AC耦合输入/输出（通过离网插座）</td>
    <td>输入额定电压</td>
    <td>—</td>
    <td>230V</td>
  </tr>
  <tr>
    <td>输入额定电流</td>
    <td>—</td>
    <td>5.2A</td>
  </tr>
  <tr>
    <td>输入频率</td>
    <td>—</td>
    <td>50Hz</td>
  </tr>
  <tr>
    <td>输入额定功率</td>
    <td>—</td>
    <td>1200VA</td>
  </tr>
  <tr>
    <td>输出最大功率</td>
    <td>—</td>
    <td>2300W</td>
  </tr>
  <tr>
    <td colspan="4" style={{ textAlign: 'center' }}><strong>系统输入特性-PV输入</strong></td>
  </tr>
  <tr>
    <td>端口简述</td>
    <td>输入制式</td>
    <td colspan="2">2路1200W光伏输入，每路额定功率为600W。</td>
  </tr>
  <tr>
    <td rowspan="3">输入PV电压</td>
    <td>输入电压范围</td>
    <td colspan="2">DC电压范围：10&#126;60VDC</td>
  </tr>
  <tr>
    <td>额定输入电压</td>
    <td colspan="2">36VDC</td>
  </tr>
  <tr>
    <td>MPPT满功率电压范围</td>
    <td colspan="2">38-48VDC</td>
  </tr>
  <tr>
    <td rowspan="2">输入PV电流</td>
    <td>最大电流</td>
    <td colspan="2">16A（9-16V电压范围输入时限流10A）</td>
  </tr>
  <tr>
    <td>额定电流</td>
    <td colspan="2">15A</td>
  </tr>
  <tr>
    <td rowspan="2">输入PV功率</td>
    <td>额定输入功率</td>
    <td colspan="2">1200W</td>
  </tr>
  <tr>
    <td>MPPT效率</td>
    <td colspan="2">静态MPPT效率：&gt;99%</td>
  </tr>
  <tr>
    <td colspan="4" style={{ textAlign: 'center' }}><strong>系统输出特性-AC输出（离网）</strong></td>
  </tr>
  <tr>
    <td>端口简述</td>
    <td>输出制式</td>
    <td colspan="2">1路220V&#126;240VAC单相输出，L/N两线制</td>
  </tr>
  <tr>
    <td rowspan="2">输出AC电压</td>
    <td>输出电压范围</td>
    <td colspan="2">220-240V</td>
  </tr>
  <tr>
    <td>输出频率</td>
    <td colspan="2">50Hz</td>
  </tr>
  <tr>
    <td rowspan="3">输出AC电流</td>
    <td>额定输出电流</td>
    <td colspan="2">5.2A</td>
  </tr>
  <tr>
    <td>过流保护</td>
    <td colspan="2">10A，100ms</td>
  </tr>
  <tr>
    <td>AC侧短路保护</td>
    <td colspan="2">关机，100ms后自动重启，连续三次故障主动通讯后执行关机</td>
  </tr>
  <tr>
    <td rowspan="2">输出AC功率</td>
    <td>L1-N额定有功功率</td>
    <td colspan="2">1200W</td>
  </tr>
  <tr>
    <td>输出最大功率</td>
    <td colspan="2">15s的峰值有功功率1800W，15s后有功功率为1200W，如果负载功率超过1200W，则采用恒功率输出。<br />支持升维驱动，功率超过1200W时，可带动1960W阻性负载持续工作</td>
  </tr>
  <tr>
    <td rowspan="2">UPS功能</td>
    <td>UPS输出功率</td>
    <td>—</td>
    <td>1000W</td>
  </tr>
  <tr>
    <td>UPS切换时间</td>
    <td>—</td>
    <td>&lt;10ms</td>
  </tr>
  <tr>
    <td colspan="4" style={{ textAlign: 'center' }}><strong>电池包参数</strong></td>
  </tr>
  <tr>
    <td rowspan="8">电池参数</td>
    <td>电池类型</td>
    <td colspan="2">LFP</td>
  </tr>
  <tr>
    <td>电压范围</td>
    <td colspan="2">电压范围：27.5&#126;40.1V；标称电压：35.2V</td>
  </tr>
  <tr>
    <td>标称容量(AH)</td>
    <td colspan="2">46.5</td>
  </tr>
  <tr>
    <td>标称能量（Wh）</td>
    <td colspan="2">1636Wh</td>
  </tr>
  <tr>
    <td>循环次数</td>
    <td>6000（80% DoD）</td>
    <td>6000（80% DoD、70% EoL）</td>
  </tr>
  <tr>
    <td>重量（kg）</td>
    <td colspan="2">&lt;11kg</td>
  </tr>
  <tr>
    <td>运行温度</td>
    <td colspan="2">充电：-20&#126;55℃<br />放电：-30&#126;55℃</td>
  </tr>
  <tr>
    <td>尺寸</td>
    <td colspan="2">300 × 215 × 156 mm</td>
  </tr>
  <tr>
    <td colspan="4" style={{ textAlign: 'center' }}><strong>前面板特性：按键开关/指示灯</strong></td>
  </tr>
  <tr>
    <td>旋钮开关</td>
    <td>旋钮开关</td>
    <td colspan="2">状态1：并网模式；状态2：关机；状态3：离网模式，通过旋钮选择对应的位置。</td>
  </tr>
  <tr>
    <td>船型开关</td>
    <td>船型开关</td>
    <td colspan="2">OFF 档强制关机。ON 档允许开机，随后将旋钮转到并网或离网模式即可启动。</td>
  </tr>
  <tr>
    <td rowspan="9"></td>
    <td rowspan="3">SOC指示灯</td>
    <td colspan="2">4格横向排列灯，1格代表电量25%</td>
  </tr>
  <tr>
    <td colspan="2">充电：当前电量代表的灯珠依次闪烁<br />比如当前电量为60%，则充电状态下第 1、2、3 颗灯珠依次闪烁，第 4 颗灯珠不亮</td>
  </tr>
  <tr>
    <td colspan="2">放电：当前电量代表的灯珠常亮，最后一格电量闪烁</td>
  </tr>
  <tr>
    <td>光伏指示灯</td>
    <td colspan="2">常亮：光伏工作。</td>
  </tr>
  <tr>
    <td>电网充电方向灯</td>
    <td colspan="2">常亮表示并网充放电中。</td>
  </tr>
  <tr>
    <td>AC放电指示灯</td>
    <td colspan="2">常亮表示离网模式下AC放电</td>
  </tr>
  <tr>
    <td>服务器指示灯</td>
    <td colspan="2">连接成功，常亮；连接失败：灭</td>
  </tr>
  <tr>
    <td>电源/状态指示灯</td>
    <td colspan="2">采用双色灯，绿色表示正常运行，红色表示故障，关闭表示未开机。</td>
  </tr>
  <tr>
    <td>电表指示灯</td>
    <td colspan="2">连接成功，常亮；连接失败：灭</td>
  </tr>
  <tr>
    <td colspan="4" style={{ textAlign: 'center' }}><strong>通信</strong></td>
  </tr>
  <tr>
    <td rowspan="3">外部通讯</td>
    <td>蓝牙</td>
    <td colspan="2">工作频率：2.402GHz-2.480GHz<br />无线标准：BLE5.1<br />发射功率：Max 7dBm</td>
  </tr>
  <tr>
    <td>wifi</td>
    <td colspan="2">工作频率：2.412GHz-2.472GHz（CH1&#126;CH13）<br />无线标准：802.11 b/g/n/ax</td>
  </tr>
  <tr>
    <td>4G</td>
    <td colspan="2">工作频率：FDD-LTE: B1/B3/B5/B7/B8/ B20/B28   GSM: 850/900/1800/ 1900 MHz</td>
  </tr>
  <tr>
    <td colspan="4" style={{ textAlign: 'center' }}><strong>机械结构</strong></td>
  </tr>
  <tr>
    <td>重量</td>
    <td>重量</td>
    <td colspan="2">16kg</td>
  </tr>
  <tr>
    <td>安装方式</td>
    <td>安装方式</td>
    <td colspan="2">落地安装</td>
  </tr>
  <tr>
    <td>外形尺寸规格</td>
    <td>布置尺寸(mm)</td>
    <td colspan="2">300 × 215 × 250 mm</td>
  </tr>
  <tr>
    <td colspan="4" style={{ textAlign: 'center' }}><strong>环境要求</strong></td>
  </tr>
  <tr>
    <td>存储环境温度</td>
    <td>存储温度</td>
    <td colspan="2">存储3个月：-20&#126;45℃<br />存储6个月：0&#126;45℃</td>
  </tr>
  <tr>
    <td>工作环境温度</td>
    <td>工作温度</td>
    <td colspan="2">充电：-20～45℃<br />放电：-20&#126;45℃<br />当温度低于0℃充电时，电加热会启动并加热至5℃后停止</td>
  </tr>
  <tr>
    <td>工作环境湿度</td>
    <td>工作湿度</td>
    <td colspan="2">5%～90%RH</td>
  </tr>
  <tr>
    <td>冷却概述</td>
    <td>冷却条件</td>
    <td colspan="2">风冷</td>
  </tr>
  <tr>
    <td>海拔</td>
    <td>工作海拔</td>
    <td colspan="2">低于2000m</td>
  </tr>
  <tr>
    <td>防护</td>
    <td>防护等级</td>
    <td colspan="2">IP54</td>
  </tr>
  <tr>
    <td>工作噪声</td>
    <td>噪音测试</td>
    <td colspan="2">35dB</td>
  </tr>
  <tr>
    <td colspan="4" style={{ textAlign: 'center' }}><strong>可靠性要求</strong></td>
  </tr>
  <tr>
    <td>使用寿命</td>
    <td>质保期</td>
    <td colspan="2">5年</td>
  </tr>
  <tr>
    <td>认证标准</td>
    <td>认证标准</td>
    <td>IEC 62619<br />IEC/EN 62109-1/-2<br />EN  61000-6-1/-2-3-4<br />VDE-AR-N 4105 &amp;VDE 0124<br />UN38.3+MSDS+空海运鉴定书<br />Rohs2.0, Reach<br />无线EMC EN 301 489-1/-17/-52<br />RF  EN 300328, EN 301511, EN 301908-1/-13, EN62311</td>
    <td>IEC 62619<br />IEC/EN 62109-1/-2<br />EN  61000-6-1/-2-3-4<br />VDE-AR-N 4105 &amp;VDE 0124<br />UN38.3+MSDS+空海运鉴定书<br />Rohs2.0<br />无线EMC EN 301 489-1/-17/-52<br />RF  EN 300328, EN 301511, EN 301908-1/-13, EN62311</td>
  </tr>
</tbody>
</table>

</details>

## 1200 系列

<details className="spec-details">
<summary>查看技术参数</summary>

<table><thead>
  <tr>
    <th colspan="2"> 型号 </th>
    <th>SolidFlex 1200</th>
  </tr>
</thead><tbody>

  <tr>
    <td colspan="3" style={{ textAlign: 'center' }}>**系统输入特性-AC输出** </td>
  </tr>
  <tr>
    <td rowspan="9">AC输出-并网 </td>
    <td>输出制式 </td>
    <td>230V AC单相，L/N/PE</td>
  </tr>
  <tr>
    <td>额定输出电压 </td>
    <td>230V±5%</td>
  </tr>
  <tr>
    <td>输出电压范围 </td>
    <td>184-253V a.c.</td>
  </tr>
  <tr>
    <td>额定输出电流 </td>
    <td>3.5A±10%</td>
  </tr>
  <tr>
    <td> 最大输出电流 </td>
    <td>5.3A±5%</td>
  </tr>
  <tr>
    <td> 额定输出频率 </td>
    <td>50Hz±0.5Hz</td>
  </tr>
  <tr>
    <td> 额定输出功率 </td>
    <td>德国，奥地利默认800W±5%，法国，比利时，荷兰默认1200W±5%</td>
  </tr>
  <tr>
    <td>最大输出功率  </td>
    <td>无微逆：1200W±5%<br />微逆耦合：2300W±5%</td>
  </tr>
  <tr>
    <td>功率因数（PF） </td>
    <td>额定功率下PF＞0.99，0.8lagging&#126;0.8leading范围内连续可调</td>
  </tr>
  <tr>
    <td rowspan="9">AC输出-离网 </td>
    <td>输出制式 </td>
    <td>230V AC单相，L/N/PE</td>
  </tr>
  <tr>
    <td>额定输出电压 </td>
    <td>230V±5%</td>
  </tr>
  <tr>
    <td>额定输出电流 </td>
    <td>5.3A±10%</td>
  </tr>
  <tr>
    <td>过流保护 </td>
    <td>7.5A, 100ms</td>
  </tr>
  <tr>
    <td> 额定输出频率 </td>
    <td>50Hz±0.5Hz</td>
  </tr>
  <tr>
    <td> 功率因数（PF） </td>
    <td>0.8&#126;1.0，兼容阻性负载和感性负载</td>
  </tr>
  <tr>
    <td> 最大可持续输出有功功率 </td>
    <td>单主机最大输出900W<br />1+1组合及以上最大输出1200W<br />偏差值±5%</td>
  </tr>
  <tr>
    <td>过载输出策略  </td>
    <td>1224W&#126;1320W，支持30s过载输出，随后自动降额至1200W稳态输出或触发过流保护（基于是否开启升维驱动）；<br />1320W&#126;1500W，支持15s过载输出，随后自动降额至1500W稳态输出或触发过流保护（基于是否开启升维驱动）；<br />超过1500W以上功率，100ms后自动降额或触发过流保护（基于是否开启升维驱动）<br />单主机输出超过1250W以上功率，100ms后自动降额或触发过流保护（基于是否开启升维驱动）<br />升维驱动模式：通过预充电电容与动态电压补偿，可支持1500W阻性负载持续运行（环境≤35℃）</td>
  </tr>
  <tr>
    <td>EPS输出  </td>
    <td>切换时间＜10ms，最大输出功率1200W</td>
  </tr>
  <tr>
    <td colspan="3" style={{ textAlign: 'center' }}>**系统输入特性-AC输入** </td>
  </tr>
  <tr>
    <td rowspan="6">AC输入 </td>
    <td> 额定输入电压 </td>
    <td>220V/230V/240V</td>
  </tr>
  <tr>
    <td> 输入电压范围 </td>
    <td>184-253V</td>
  </tr>
  <tr>
    <td> 额定输入频率 </td>
    <td>50Hz±0.5Hz</td>
  </tr>
  <tr>
    <td> 额定输入电流 </td>
    <td>5.3A±10%</td>
  </tr>
  <tr>
    <td> 最大输入电流 </td>
    <td>10A±5%（EPS带载工况）</td>
  </tr>
  <tr>
    <td> 最大可持续输入功率 </td>
    <td>单主机最大输入900W<br />1+1组合最大输入1200W<br />EPS带载工况下，最大支持2400W<br />偏差范围：±5%</td>
  </tr>
  <tr>
    <td rowspan="4">AC耦合输入/输出（通过离网插座） </td>
    <td> 额定输入电压 </td>
    <td>230V±5%</td>
  </tr>
  <tr>
    <td> 额定输入电流</td>
    <td>5.3A±10%</td>
  </tr>
  <tr>
    <td> 额定输入频率</td>
    <td>50Hz±0.5Hz</td>
  </tr>
  <tr>
    <td> 额定输入功率</td>
    <td>1200W±5%(硬件max：1800w)</td>
  </tr>

  <tr>
    <td colspan="3" style={{ textAlign: 'center' }}>**系统输入特性-PV输入** </td>
  </tr>
  <tr>
    <td rowspan="3">端口简述 </td>
    <td> 输入制式 </td>
    <td>4pin，两个功率pin，两个信号pin。</td>
  </tr>
  <tr>
    <td>接口类型 </td>
    <td>MC4</td>
  </tr>
  <tr>
    <td>接口个数 </td>
    <td>4路</td>
  </tr>
  <tr>
    <td rowspan="5">输入PV电压 </td>
    <td> 每路输入电压范围 </td>
    <td>10&#126;60VDC</td>
  </tr>
  <tr>
    <td>MPPT工作电压范围</td>
    <td>15&#126;55VDC</td>
  </tr>
  <tr>
    <td>启动电压</td>
    <td>11V±1V</td>
  </tr>
  <tr>
    <td>MPPT满功率电压范围</td>
    <td>40-55VDC</td>
  </tr>
  <tr>
    <td>MPPT个数</td>
    <td>4个</td>
  </tr>
  <tr>
    <td rowspan="2">输入PV电流 </td>
    <td> 每路最大电流 </td>
    <td>16A±5%</td>
  </tr>
  <tr>
    <td>MPPT短路电流</td>
    <td>20A±5%</td>
  </tr>
  <tr>
    <td rowspan="2">输入PV功率 </td>
    <td> 最大输入功率 </td>
    <td>每路 600W±5%，总共2400W±5%</td>
  </tr>
  <tr>
    <td>MPPT效率</td>
    <td>静态MPPT效率：&gt;99%</td>
  </tr>

  <tr>
    <td colspan="3" style={{ textAlign: 'center' }}>**内部电池包参数** </td>
  </tr>
  <tr>
    <td rowspan="8">电池参数</td>
    <td>电池类型 </td>
    <td>磷酸铁锂半固态</td>
  </tr>
  <tr>
    <td>电压范围 </td>
    <td>电压范围：5.0&#126;6.9V；标称电压：6.4V</td>
  </tr>
  <tr>
    <td>标称容量(AH) </td>
    <td>280Ah</td>
  </tr>
  <tr>
    <td>标称能量（Wh） </td>
    <td>1792Wh</td>
  </tr>
  <tr>
    <td>循环次数(100%DoD) </td>
    <td>25℃，≥8000（70%容量保持率）</td>
  </tr>
  <tr>
    <td>重量（kg） </td>
    <td>12kg±1kg</td>
  </tr>
  <tr>
    <td>运行温度 </td>
    <td>充电：0&#126;60℃<br />放电：-30&#126;60℃</td>
  </tr>
  <tr>
    <td>电芯尺寸 </td>
    <td>174.2 × 71.7 × 207.1 mm</td>
  </tr>
  <tr>
    <td colspan="3" style={{ textAlign: 'center' }}>**电池包扩展接口** </td>
  </tr>
  <tr>
    <td>端口简述 </td>
    <td>输入制式</td>
    <td>4pin，两个功率pin，两个信号pin。</td>
  </tr>
  <tr>
    <td>电池包扩展个数 </td>
    <td>扩展个数</td>
    <td>1&#126;5个<br />兼容2度电和4度电电池扩展包</td>
  </tr>
  <tr>
    <td rowspan="2">输入电压</td>
    <td>额定电压 </td>
    <td>400V±3V</td>
  </tr>
  <tr>
    <td>额定电流 </td>
    <td>10A±10%</td>
  </tr>
  <tr>
    <td colspan="3" style={{ textAlign: 'center' }}>**前面板特性：按键开关/指示灯** </td>
  </tr>
  <tr>
    <td rowspan="3">开关机按键</td>
    <td>开关机按键</td>
    <td>可自动回弹开关</td>
  </tr>
  <tr>
    <td>按键逻辑</td>
    <td>开机状态，长按2s按键，指示灯熄灭，设备关机。<br />关机状态下，长按2s按键，指示灯亮起，设备开机。</td>
  </tr>
  <tr>
    <td>显示颜色</td>
    <td>1. 关机状态下处于熄灭状态。<br />2. 开机状态下处于绿灯常亮<br />3. 设备故障时红灯常亮<br />4. 设备OTA升级时绿灯1Hz闪烁</td>
  </tr>
  <tr>
    <td>开关机按键</td>
    <td>指示灯状态</td>
    <td>熄灭：设备关机<br />绿灯常亮：正常开机<br />红灯常亮：设备故障<br />绿灯以 1 Hz 闪烁：固件升级中</td>
  </tr>
            <tr>
    <td colspan="3" style={{ textAlign: 'center' }}>**通讯** </td>
  </tr>
  <tr>
    <td rowspan="2">外部通讯</td>
    <td>蓝牙</td>
    <td>工作频率：2.400GHz-2.4835GHz<br />无线标准：BLE5.0<br />发射功率：Max 20dBm</td>
  </tr>
  <tr>
    <td>WiFi</td>
    <td>工作频率：2412 &#126; 2484 MHz，5180 &#126; 5885 MHz<br />无线标准：802.11 b/g/n/ax  发射工作：Max 17dBm</td>
  </tr>
  <tr>
    <td colspan="3" style={{ textAlign: 'center' }}>**机械设计** </td>
  </tr>
  <tr>
    <td>重量</td>
    <td>重量</td>
    <td>21.5kg±1kg</td>
  </tr>
  <tr>
    <td>安装</td>
    <td>安装方式</td>
    <td>上下堆叠锁定，整体靠墙锁定，底座支撑脚调整水平</td>
  </tr>
  <tr>
    <td>外形尺寸规格</td>
    <td>产品尺寸</td>
    <td>425 × 195 × 260 mm</td>
  </tr>
  <tr>
    <td colspan="3" style={{ textAlign: 'center' }}>**环境要求** </td>
  </tr>
  <tr>
    <td>存储环境温度</td>
    <td>存储温度</td>
    <td>存储1个月：-20&#126;60℃<br />存储6个月：0&#126;40℃</td>
  </tr>
  <tr>
    <td>工作环境温度</td>
    <td>工作温度</td>
    <td>充电：-20～55℃<br />放电：-20&#126;55℃<br />当电芯温度低于1℃时，电加热会启动并加热至5℃后停止，额定功率55W±5W，-20度环温条件，额定加热功率下，加热速率为5℃/50分钟。</td>
  </tr>
  <tr>
    <td>工作环境湿度</td>
    <td>工作湿度</td>
    <td>5%～90%RH</td>
  </tr>
  <tr>
    <td>冷却概述</td>
    <td>冷却条件</td>
    <td>自然冷却</td>
  </tr>
  <tr>
    <td>海拔</td>
    <td>工作海拔</td>
    <td>默认低于2000m，2000m以上进行降额，降额策略与高温降额相同</td>
  </tr>
  <tr>
    <td>防护</td>
    <td>防护等级</td>
    <td>IP65(不包含离网输出口，离网输出口为IP54)</td>
  </tr>
  <tr>
    <td>工作噪声</td>
    <td>噪音测试</td>
    <td>低于25dB（满载工况，半消声室，背景噪音≤18dB，测量距离1.0m）</td>
  </tr>

  <tr>
    <td colspan="3" style={{ textAlign: 'center' }}>**可靠性要求** </td>
  </tr>
  <tr>
    <td>环境与振动测试</td>
    <td>环境与振动测试</td>
    <td>包含低温存储、高温存储、温度冲击试验、低温工作、高温工作、高低温循环工作、低气压、高温高湿、高温高湿（工作）、交变湿热、高温循环寿命、中性盐雾、倾倒测试、振动测试，详见可靠性测试计划。</td>
  </tr>
  <tr>
    <td rowspan="5">认证标准</td>
    <td>安规认证</td>
    <td>IEC 62619<br />IEC/EN 62109-1/-2<br />EN  61000-6-1/-2-3-4<br />EN IEC 60730 附录M</td>
  </tr>
  <tr>
    <td>无线模块认证</td>
    <td>无线EMC EN 301 489-1/-17/-52<br />RF  EN 301511, EN 301908-1/-13, EN62311</td>
  </tr>
  <tr>
    <td>电池运输认证</td>
    <td>UN38.3+MSDS+空海运鉴定书</td>
  </tr>
  <tr>
    <td>RoSH认证</td>
    <td>Rosh2.0，IEC 62321</td>
  </tr>
  <tr>
    <td>并网认证</td>
    <td>VDE-AR-N 4105（德国）</td>
  </tr>
  <tr>
    <td colspan="3" style={{ textAlign: 'center' }}>**端子要求** </td>
  </tr>
  <tr>
    <td rowspan="3">ACGrid</td>
    <td>额定参数</td>
    <td>AC230V，最大电流12A，过电压等级III</td>
  </tr>
  <tr>
    <td>防护等级</td>
    <td>IP65</td>
  </tr>
  <tr>
    <td>其他要求</td>
    <td>插头满足IEC62109的探针测试。</td>
  </tr>
  <tr>
    <td rowspan="3">ACOUT</td>
    <td>额定参数</td>
    <td>AC250V，最大电流16A，过电压等级II</td>
  </tr>
  <tr>
    <td>防护等级</td>
    <td>无。</td>
  </tr>
  <tr>
    <td>其他要求</td>
    <td>采用1个CCE7/4欧规插座，支持IP54防护</td>
  </tr>
  <tr>
    <td rowspan="3">PV输入端子</td>
    <td>额定参数</td>
    <td>额定电压60V，额定电流25A，过电压等级II</td>
  </tr>
  <tr>
    <td>防护等级</td>
    <td>IP65</td>
  </tr>
  <tr>
    <td>其他要求</td>
    <td>采用MC4端子</td>
  </tr>
  <tr>
    <td rowspan="3">电池包扩展端子</td>
    <td>额定参数</td>
    <td>两个功率线，功率线额定电压500V，额定电流10A。两个信号线，额定电压为5V，额定电流为10mA。</td>
  </tr>
  <tr>
    <td>防护等级</td>
    <td>IP65</td>
  </tr>
  <tr>
    <td>其他要求</td>
    <td>方便进行堆叠,满足IEC62109的探针测试要求。</td>
  </tr>
  <tr>
    <td colspan="3" style={{ textAlign: 'center' }}>**配件要求** </td>
  </tr>
  <tr>
    <td>配件要求</td>
    <td>并网 AC 连接线 1 根，3 × 1.5 mm²，长 3 m。</td>
  </tr>
</tbody></table>

</details>

## 2000 系列

<details className="spec-details">
<summary>查看技术参数</summary>

<table><thead>
  <tr>
    <th colspan="2"> 型号 </th>
    <th>SolidFlex 2000</th>
    <th>SolidFlex 2000Eco</th>
    <th>PowerFlex 2000</th>
    <th>PowerFlex 2000Eco</th>
  </tr>
</thead><tbody>

  <tr>
    <td colspan="6" style={{ textAlign: 'center' }}>**系统输入特性-AC输出** </td>
  </tr>
  <tr>
    <td rowspan="9">AC输出-并网 </td>
    <td>输出制式 </td>
    <td colspan="4">230V AC单相，L/N/PE </td>
  </tr>
  <tr>
    <td>额定输出电压 </td>
    <td colspan="4"> 230V±5%</td>
  </tr>
  <tr>
    <td>输出电压范围 </td>
    <td colspan="4"> 184-253V a.c.</td>
  </tr>
  <tr>
    <td>额定输出电流 </td>
    <td colspan="4"> 3.5A±10% </td>
  </tr>
  <tr>
    <td> 最大输出电流 </td>
    <td colspan="4"> 16A±5% </td>
  </tr>
  <tr>
    <td> 额定输出频率 </td>
    <td colspan="4"> 50Hz±0.5Hz </td>
  </tr>
  <tr>
    <td> 额定输出功率 </td>
    <td colspan="4"> 德国、奥地利默认800W±5%；<br />法国、比利时、荷兰默认2400W±5% </td>
  </tr>
  <tr>
    <td>最大输出功率  </td>
    <td colspan="4"> 3600W±5%</td>
  </tr>
  <tr>
    <td>功率因数（PF） </td>
    <td colspan="4"> 额定功率下PF＞0.99，0.8lagging～0.8leading范围内连续可调</td>
  </tr>
  <tr>
    <td rowspan="9">AC输出-离网 </td>
    <td>输出制式 </td>
    <td colspan="4">230V AC单相，L/N/PE </td>
  </tr>
  <tr>
    <td>额定输出电压 </td>
    <td colspan="4"> 230V±5%</td>
  </tr>
  <tr>
    <td>额定输出电流 </td>
    <td colspan="4"> 10.5A±10%</td>
  </tr>
  <tr>
    <td>过流保护 </td>
    <td colspan="4"> 15A, 100ms</td>
  </tr>
  <tr>
    <td> 额定输出频率 </td>
    <td colspan="4"> 50Hz±0.5Hz</td>
  </tr>
  <tr>
    <td> 功率因数（PF） </td>
    <td colspan="4"> 0.8～1.0，兼容阻性负载和感性负载 </td>
  </tr>
  <tr>
    <td> 最大可持续输出有功功率 </td>
    <td colspan="2"> 单主机最大输出1000W；<br />1+1组合最大输出2000W；<br />1+2组合及以上最大输出2400W<br />（偏差值±5%）</td>
    <td colspan="2"> 单主机最大输出1200W；<br />1+1组合及以上最大输出2400W<br />（偏差值±5%）</td>
  </tr>
  <tr>
    <td>过载输出策略  </td>
    <td colspan="4">2448W～2640W，支持30s过载输出，随后自动降额至2400W稳态输出或触发过流保护（基于是否开启升维驱动）；<br />2640W～3000W，支持15s过载输出，随后自动降额至2400W稳态输出或触发过流保护（基于是否开启升维驱动）；<br />超过3000W以上功率，100ms后自动降额或触发过流保护（基于是否开启升维驱动）；<br /><br />升维驱动模式：通过预充电电容与动态电压补偿，可支持3000W阻性负载持续运行（环境≤35℃）</td>
  </tr>
  <tr>
    <td>EPS输出  </td>
    <td colspan="4">切换时间＜10ms，最大输出功率2400W </td>
  </tr>
  <tr>
    <td colspan="6" style={{ textAlign: 'center' }}>**系统输入特性-AC输入** </td>
  </tr>
  <tr>
    <td rowspan="6">AC输入 </td>
    <td> 额定输入电压 </td>
    <td colspan="4"> 220V/230V/240V </td>
  </tr>
  <tr>
    <td> 输入电压范围 </td>
    <td colspan="4"> 184-253V </td>
  </tr>
  <tr>
    <td> 额定输入频率 </td>
    <td colspan="4"> 50Hz±0.5Hz </td>
  </tr>
  <tr>
    <td> 额定输入电流 </td>
    <td colspan="4"> 10.5A±10% </td>
  </tr>
  <tr>
    <td> 最大输入电流 </td>
    <td colspan="4"> 16A±5%（EPS带载工况） </td>
  </tr>
  <tr>
    <td> 最大可持续输入功率 </td>
    <td colspan="2"> 单主机最大输入900W；<br />1+1组合最大输入1800W；<br />1+2组合及以上最大输入2400W；<br />EPS带载工况下，最大支持3600W；<br />（偏差范围：±5%）</td>
    <td colspan="2"> 单主机最大输入1000W；<br />1+1组合最大输入2000W；<br />1+2组合及以上最大输入2400W；<br />EPS带载工况下，最大支持3600W；<br />（偏差范围：±5%）</td>
  </tr>
  <tr>
    <td rowspan="4">AC耦合输入/输出（通过离网插座） </td>
    <td> 额定输入电压 </td>
    <td colspan="4"> 230V±5%</td>
  </tr>
  <tr>
    <td> 额定输入电流</td>
    <td colspan="4"> 10.5A±10%</td>
  </tr>
  <tr>
    <td> 额定输入频率</td>
    <td colspan="4">50Hz±0.5Hz </td>
  </tr>
  <tr>
    <td> 额定输入功率</td>
    <td colspan="4"> 2400W±5%</td>
  </tr>

  <tr>
    <td colspan="6" style={{ textAlign: 'center' }}>**系统输入特性-PV输入** </td>
  </tr>
  <tr>
    <td rowspan="3">端口简述 </td>
    <td> 输入制式 </td>
    <td>直流</td>
    <td> /</td>
    <td> 直流</td>
    <td> / </td>
  </tr>
  <tr>
    <td>接口类型 </td>
    <td>MC4</td>
    <td> /</td>
    <td> MC4</td>
    <td> / </td>
  </tr>
  <tr>
    <td>接口个数 </td>
    <td>4路</td>
    <td> /</td>
    <td> 4路</td>
    <td> / </td>
  </tr>
  <tr>
    <td rowspan="5">输入PV电压 </td>
    <td> 每路输入电压范围 </td>
    <td>10～60VDC</td>
    <td> /</td>
    <td> 10～60VDC</td>
    <td> / </td>
  </tr>
  <tr>
    <td>MPPT工作电压范围</td>
    <td>15～55VDC</td>
    <td> /</td>
    <td> 15～55VDC</td>
    <td> / </td>
  </tr>
  <tr>
    <td>启动电压</td>
    <td>11V±1V</td>
    <td> /</td>
    <td> 11V±1V</td>
    <td> / </td>
  </tr>
  <tr>
    <td>MPPT满功率电压范围</td>
    <td>37～55VDC</td>
    <td> /</td>
    <td> 37～55VDC</td>
    <td> / </td>
  </tr>
  <tr>
    <td>MPPT个数</td>
    <td>4个</td>
    <td> /</td>
    <td> 4个</td>
    <td> / </td>
  </tr>
  <tr>
    <td rowspan="3">输入PV电流 </td>
    <td> 每路最大电流 </td>
    <td>16A±5%</td>
    <td> / </td>
    <td>16A±5%</td>
    <td> / </td>
  </tr>
  <tr>
    <td>每路额定电流</td>
    <td>15A±5%</td>
    <td> /</td>
    <td> 15A±5%</td>
    <td> / </td>
  </tr>
  <tr>
    <td>MPPT短路电流</td>
    <td>20A</td>
    <td> /</td>
    <td>20A</td>
    <td> / </td>
  </tr>
  <tr>
    <td rowspan="2">输入PV功率 </td>
    <td> 最大输入功率 </td>
    <td>每路600W，总共2400W</td>
    <td> / </td>
    <td>每路600W，总共2400W</td>
    <td> / </td>
  </tr>
  <tr>
    <td>MPPT效率</td>
    <td>静态MPPT效率：>99%</td>
    <td> / </td>
    <td>静态MPPT效率：>99%</td>
    <td> / </td>
  </tr>

  <tr>
    <td colspan="6" style={{ textAlign: 'center' }}>**内部电池包参数** </td>
  </tr>
  <tr>
    <td rowspan="8">电池参数</td>
    <td>电池类型 </td>
    <td colspan="2">磷酸铁锂半固态</td>
    <td colspan="2">普通磷酸铁锂</td>
  </tr>
  <tr>
    <td>电压范围 </td>
    <td colspan="4">电压范围：5.0～7.3V；标称电压：6.4V</td>
  </tr>
  <tr>
    <td>标称容量(AH) </td>
    <td colspan="2">280Ah </td>
    <td colspan="2">314Ah </td>
  </tr>
  <tr>
    <td>标称能量（Wh） </td>
    <td colspan="2">1792Wh </td>
    <td colspan="2">2009.6Wh </td>
  </tr>
  <tr>
    <td>循环次数(100%DoD) </td>
    <td colspan="4">25℃，≥8000（70%容量保持率） </td>
  </tr>
  <tr>
    <td>重量（kg） </td>
    <td colspan="2">11kg </td>
    <td colspan="2">11.5kg </td>
  </tr>
  <tr>
    <td>运行温度 </td>
    <td colspan="2">充电：0～60℃；<br />放电：-30～60℃ </td>
    <td colspan="2">充电：0～60℃；<br />放电：-30～60℃</td>
  </tr>
  <tr>
    <td>电芯尺寸 </td>
    <td colspan="2">174.2 × 71.7 × 207.1 mm </td>
    <td colspan="2">174 × 71.75 × 206.8 mm </td>
  </tr>
  <tr>
    <td colspan="6" style={{ textAlign: 'center' }}>**电池包扩展接口** </td>
  </tr>
  <tr>
    <td>端口简述 </td>
    <td>输入制式</td>
    <td colspan="4">4pin，两个功率pin，两个信号pin。</td>
  </tr>
  <tr>
    <td>电池包扩展个数 </td>
    <td>扩展个数</td>
    <td colspan="4">1&#126;5个</td>
  </tr>
  <tr>
    <td rowspan="3">输入电压</td>
    <td>额定电压 </td>
    <td colspan="4">400V±3V</td>
  </tr>
  <tr>
    <td>额定电流 </td>
    <td colspan="4">10A±10%</td>
  </tr>
  <tr>
    <td>额定功率 </td>
    <td colspan="4">4000W±5%</td>
  </tr>

  <tr>
    <td colspan="6" style={{ textAlign: 'center' }}>**前面板特性：按键开关/指示灯** </td>
  </tr>
  <tr>
    <td rowspan="3">开关机按键</td>
    <td>开关机按键</td>
    <td colspan="4">可自动回弹开关</td>
  </tr>
  <tr>
    <td>按键逻辑</td>
    <td colspan="4">**开机状态：**<br />长按2s按键，LED灯条执行关机动画；<br />长按持续10s则显示重置效果并进行重置，如果按键未达到10s，则执行设备关机流程；<br /><br />**关机状态：**<br />长按2s按键，LED灯条执行开机动画，继续长按无其他反应。</td>
  </tr>
  <tr>
    <td>显示颜色</td>
    <td colspan="4">开关状态指示灯（开关按钮灯），故障时红色灯亮（BMS故障），正常运行绿色指示灯亮</td>
  </tr>
  <tr>
    <td rowspan="11">灯带显示</td>
    <td rowspan="3">显示灯带</td>
    <td colspan="4">采用红、黄、蓝、绿4个灯</td>
  </tr>
  <tr>
    <td colspan="4">每个灯可以单独进行控制，可以进行SOC以及动态显示</td>
  </tr>
  <tr>
    <td colspan="4">支持控制LED灯亮暗调节</td>
  </tr>
  <tr>
    <td rowspan="8">显示逻辑</td>
    <td colspan="4">**待机**：显示当前的SOC，按照百分比显示，从底部到顶部延伸。灯条为蓝色</td>
  </tr>
  <tr>
    <td colspan="4">**放电**：显示从SOC到底部（中间固定为SOC的值），整体动画时间为5s，动画时间少于2s时默认为2s时间，一直循环。灯条为蓝色</td>
  </tr>
  <tr>
    <td colspan="4">**充电**：显示从SOC到顶部的动画，整体动画时间为5s，动画时间少于2s时默认为2s时间，一直循环。灯条为绿色</td>
  </tr>
  <tr>
    <td colspan="4">**开机**：开机时显示从中间到两侧的动画，整体显示时间为2.5s，循环一次。灯条为蓝色</td>
  </tr>
  <tr>
    <td colspan="4">**关机**：关机时显示从两侧到中间的动画，整体显示时间为2.5s，循环一次。灯条为蓝色</td>
  </tr>
  <tr>
    <td colspan="4">**云平台未连接**：显示黄色灯条，显示当前SOC，从底部延伸到顶部，按照百分比显示（仅待机状态显示，充放电不显示）</td>
  </tr>
  <tr>
    <td colspan="4">**重置**：灯条显示蓝色，同时持续闪烁3次，闪烁间隔500ms</td>
  </tr>
  <tr>
    <td colspan="4">**故障**：显示当前SOC，从底部到顶部延伸，优先级最高，灯条为红色</td>
  </tr>
            <tr>
    <td colspan="6" style={{ textAlign: 'center' }}>**通讯** </td>
  </tr>
  <tr>
    <td rowspan="4">外部通讯</td>
    <td>蓝牙</td>
    <td colspan="4">工作频率：2.400GHz-2.4835GHz；<br />无线标准：BLE5.3；<br />发射功率：Max 10dBm</td>
  </tr>
  <tr>
    <td>WiFi</td>
    <td colspan="4">工作频率：2.400GHz-2.483.5GHz；<br />无线标准：802.11 b/g/n/ax；<br />发射功率：Max 17dBm</td>
  </tr>
  <tr>
    <td>LoRa</td>
    <td colspan="4">工作频率：868MHz；<br />发射功率：+22dBm</td>
  </tr>
  <tr>
    <td>4G(选配)</td>
    <td colspan="4">工作频率：LTE-FDD:CN：B1/ 3/ 5/ 8<br />EU：B1/ 3/ 5/ 7/ 8/ 20/ 28<br />LA：B2/ 3/ 4/ 5/ 7/ 8/ 28/ 66<br />LTE-TDD :CN：B34/ 38/ 39/ 40/ 41<br />GSM: CN：B3/ 8<br />EU：B2/ 3/ 5/ 8<br />LA：B2/ 3/ 5/ 8</td>
  </tr>

  <tr>
    <td colspan="6" style={{ textAlign: 'center' }}>**机械设计** </td>
  </tr>
  <tr>
    <td>重量</td>
    <td>重量</td>
    <td colspan="2">21.5kg±1kg</td>
    <td colspan="2">22kg±1kg</td>
  </tr>
  <tr>
    <td>安装</td>
    <td>安装方式</td>
    <td colspan="4">上下堆叠锁定，整体靠墙锁定，底座支撑脚调整水平</td>
  </tr>
  <tr>
    <td>外形尺寸规格</td>
    <td>产品尺寸</td>
    <td colspan="4">425 × 195 × 260 mm</td>
  </tr>
  <tr>
    <td colspan="6" style={{ textAlign: 'center' }}>**环境要求** </td>
  </tr>
  <tr>
    <td>存储环境温度</td>
    <td>存储温度</td>
    <td colspan="4">存储1个月：-20～60℃；<br />存储6个月：0～40℃</td>
  </tr>
  <tr>
    <td>工作环境温度</td>
    <td>工作温度</td>
    <td colspan="4">充电：-20～55℃；<br />放电：-20&#126;55℃<br />当电芯温度低于1℃时，电加热会启动并加热至5℃后停止，额定功率55W，-20度环温条件，额定加热功率下，加热速率为5℃/50分钟。</td>
  </tr>
  <tr>
    <td>工作环境湿度</td>
    <td>工作湿度</td>
    <td colspan="4">5%～90%RH</td>
  </tr>
  <tr>
    <td>冷却概述</td>
    <td>冷却条件</td>
    <td colspan="4">自然冷却</td>
  </tr>
  <tr>
    <td>海拔</td>
    <td>工作海拔</td>
    <td colspan="4">默认低于2000m，2000m以上进行降额，降额策略与高温降额相同</td>
  </tr>
  <tr>
    <td>防护</td>
    <td>防护等级</td>
    <td colspan="4">IP65（不包含离网输出口，离网输出口为IP54）</td>
  </tr>
  <tr>
    <td>工作噪声</td>
    <td>噪音测试</td>
    <td colspan="4">低于25dB（满载工况，半消声室，背景噪音≤18dB，测量距离1.0m）</td>
  </tr>

  <tr>
    <td colspan="6" style={{ textAlign: 'center' }}>**可靠性要求** </td>
  </tr>
  <tr>
    <td>环境与振动测试</td>
    <td>环境与振动测试</td>
    <td colspan="4">包含低温存储、高温存储、温度冲击试验、低温工作、高温工作、高低温循环工作、低气压、高温高湿、高温高湿（工作）、交变湿热、高温循环寿命、中性盐雾、倾倒测试、振动测试，详见可靠性测试计划。</td>
  </tr>
  <tr>
    <td rowspan="5">认证标准</td>
    <td>安规认证</td>
    <td colspan="4">IEC 62619<br />IEC/EN 62109-1/-2<br />EN  61000-6-1/-2-3-4<br />EN IEC 60730</td>
  </tr>
  <tr>
    <td>无线模块认证</td>
    <td colspan="4">无线EMC EN 301 489-1/-17/-52<br />RF  EN 301511, EN 301908-1/-13, EN62311</td>
  </tr>
  <tr>
    <td>电池运输认证</td>
    <td colspan="4">UN38.3+MSDS+空海运鉴定书</td>
  </tr>
  <tr>
    <td>RoSH认证</td>
    <td colspan="4">RoHS 2.0，IEC 62321</td>
  </tr>
  <tr>
    <td>并网认证</td>
    <td colspan="4">EN50549-10（法国，荷兰），TOR Erzeuger:2022（奥地利）, C10/C11( 比利时)，VDE-AR-N 4105（德国）</td>
  </tr>
  <tr>
    <td colspan="6" style={{ textAlign: 'center' }}>**端子要求** </td>
  </tr>
  <tr>
    <td rowspan="3">ACGrid</td>
    <td>额定参数</td>
    <td colspan="4">AC230V，最大电流16A，过电压等级III</td>
  </tr>
  <tr>
    <td>防护等级</td>
    <td colspan="4">IP65</td>
  </tr>
  <tr>
    <td>其他要求</td>
    <td colspan="4">插头满足IEC62109的探针测试</td>
  </tr>
  <tr>
    <td rowspan="3">ACOUT</td>
    <td>额定参数</td>
    <td colspan="4">AC250V，最大电流16A，过电压等级II</td>
  </tr>
  <tr>
    <td>防护等级</td>
    <td colspan="4">无</td>
  </tr>
  <tr>
    <td>其他要求</td>
    <td colspan="4">采用1个CCE7/4欧规插座，支持IP54防护</td>
  </tr>
  <tr>
    <td rowspan="3">PV输入端子</td>
    <td>额定参数</td>
    <td colspan="4">额定电压60V，额定电流16A，过电压等级II</td>
  </tr>
  <tr>
    <td>防护等级</td>
    <td colspan="4">IP65</td>
  </tr>
  <tr>
    <td>其他要求</td>
    <td colspan="4">采用MC4端子</td>
  </tr>
  <tr>
    <td rowspan="3">电池包扩展端子</td>
    <td>额定参数</td>
    <td colspan="4">两个功率线，功率线额定电压500V，额定电流10A。两个信号线，额定电压为5V，额定电流为10mA</td>
  </tr>
  <tr>
    <td>防护等级</td>
    <td colspan="4">IP65</td>
  </tr>
  <tr>
    <td>其他要求</td>
    <td colspan="4">方便进行堆叠,满足IEC62109的探针测试要求</td>
  </tr>
  <tr>
    <td colspan="6" style={{ textAlign: 'center' }}>**配件要求** </td>
  </tr>
  <tr>
    <td colspan="2">配件要求</td>
    <td colspan="4">并网 AC 连接线 1 根，3 × 2.5 mm²，长 5 m。</td>
  </tr>
</tbody></table>

</details>

## 3000 系列

<details className="spec-details">
<summary>查看技术参数</summary>

<table><thead>
  <tr>
    <th colspan="2"> 型号 </th>
    <th>SolidFlex 3000 Hybrid</th>
    <th>SolidFlex 3000 AC</th>
    <th>PowerFlex 3000 Hybrid</th>
    <th>PowerFlex 3000 AC</th>
    <th>SolidFlex 3000 AC Pro</th>
    <th>SolidFlex 3000 Hybrid Pro</th>
  </tr>
</thead><tbody>

  <tr>
    <td colspan="8" style={{ textAlign: 'center' }}>**系统输入特性-AC输出** </td>
  </tr>
  <tr>
    <td rowspan="9">AC输出-并网 </td>
    <td>输出制式 </td>
    <td colspan="6">230V AC单相，L/N/PE</td>
  </tr>
  <tr>
    <td>额定输出电压 </td>
    <td colspan="6">230V±5%</td>
  </tr>
  <tr>
    <td>输出电压范围 </td>
    <td colspan="6">184-253V a.c.</td>
  </tr>
  <tr>
    <td>额定输出电流 </td>
    <td colspan="6">13A±10%</td>
  </tr>
  <tr>
    <td> 最大输出电流 </td>
    <td colspan="6">16A±10%</td>
  </tr>
  <tr>
    <td> 额定输出频率 </td>
    <td colspan="6">50Hz±0.5Hz</td>
  </tr>
  <tr>
    <td> 额定输出功率 </td>
    <td colspan="6">德国默认800W，3000W±5%</td>
  </tr>
  <tr>
    <td>最大输出功率  </td>
    <td colspan="6">3600W±5%（微逆耦合）</td>
  </tr>
  <tr>
    <td>功率因数（PF） </td>
    <td colspan="6">额定功率下PF＞0.99，0.8lagging&#126;0.8leading范围内连续可调</td>
  </tr>
  <tr>
    <td rowspan="9">AC输出-离网 </td>
    <td>输出制式 </td>
    <td colspan="6">230V AC单相，L/N/PE</td>
  </tr>
  <tr>
    <td>额定输出电压 </td>
    <td colspan="6">230V±5%</td>
  </tr>
  <tr>
    <td>额定输出电流 </td>
    <td colspan="6">13A±10%</td>
  </tr>
  <tr>
    <td>过流保护 </td>
    <td colspan="6">20A, 200ms</td>
  </tr>
  <tr>
    <td> 额定输出频率 </td>
    <td colspan="6">50Hz±0.5Hz</td>
  </tr>
  <tr>
    <td> 功率因数（PF） </td>
    <td colspan="6">0.8&#126;1.0，兼容阻性负载和感性负载</td>
  </tr>
  <tr>
    <td> 最大可持续输出有功功率 </td>
    <td colspan="2">单主机最大输出900W<br />1+1组合（3.6度电）最大输出2700W<br />1+2组合及以上最大输出3000W<br />偏差值±5%</td>
    <td colspan="4">单主机最大输出1000W<br />1+1组合（4度电）及以上最大输出3000W<br />偏差值±5%</td>
  </tr>
  <tr>
    <td>过载输出策略  </td>
    <td colspan="6">3060W&#126;3300W，支持30s过载输出，随后自动降额至3000W稳态输出或触发过流保护（基于是否开启升维驱动）；<br />3300W&#126;4500W，支持15s过载输出，随后自动降额至3000W稳态输出或触发过流保护（基于是否开启升维驱动）；<br />超过4500W以上功率，100ms后自动降额或触发过流保护（基于是否开启升维驱动）<br />升维驱动模式：可支持4500W阻性负载持续运行（环境≤35℃）</td>
  </tr>
  <tr>
    <td>EPS输出  </td>
    <td colspan="6">切换时间＜10ms，最大输出功率3000W</td>
  </tr>
  <tr>
    <td colspan="8" style={{ textAlign: 'center' }}>**系统输入特性-AC输入** </td>
  </tr>
  <tr>
    <td rowspan="6">AC输入 </td>
    <td> 额定输入电压 </td>
    <td colspan="6">230V±5%</td>
  </tr>
  <tr>
    <td> 输入电压范围 </td>
    <td colspan="6">184-253V.a.c.</td>
  </tr>
  <tr>
    <td> 额定输入频率 </td>
    <td colspan="6">50Hz±0.5Hz</td>
  </tr>
  <tr>
    <td> 额定输入电流 </td>
    <td colspan="6">13A±10%</td>
  </tr>
  <tr>
    <td> 最大输入电流 </td>
    <td colspan="6">16A±5%（EPS带载工况）</td>
  </tr>
  <tr>
    <td> 最大可持续输入功率 </td>
    <td colspan="2">单主机最大输入900W<br />1+1组合最大输入2700W<br />1+2组合及以上最大输入2700W<br />EPS带载工况下，最大支持3600W<br />偏差范围：±5%</td>
    <td colspan="4">单主机最大输入1000W<br />1+1组合及以上最大输入3000W<br />EPS带载工况下，最大支持3600W<br />偏差范围：±5%</td>
  </tr>
  <tr>
    <td rowspan="4">AC耦合输入/输出（通过离网插座） </td>
    <td> 额定输入电压 </td>
    <td colspan="6">230V±5%</td>
  </tr>
  <tr>
    <td> 额定输入电流</td>
    <td colspan="6">最大输入电流：并网：16A±10%<br />离网：5.3A±10%</td>
  </tr>
  <tr>
    <td> 额定输入频率</td>
    <td colspan="6">50Hz±0.5Hz</td>
  </tr>
  <tr>
    <td> 额定输入功率</td>
    <td colspan="6">并网：3000W±5%<br />离网：1200W±5%</td>
  </tr>

  <tr>
    <td colspan="8" style={{ textAlign: 'center' }}>**系统输入特性-PV输入** </td>
  </tr>
  <tr>
    <td rowspan="3">端口简述 </td>
    <td> 输入制式 </td>
    <td>直流</td>
    <td>无直流 PV 端口</td>
    <td>直流</td>
    <td colspan="2">无直流 PV 端口</td>
    <td>直流</td>
  </tr>
  <tr>
    <td>接口类型 </td>
    <td>MC4</td>
    <td>—</td>
    <td>MC4</td>
    <td colspan="2">—</td>
    <td>MC4</td>
  </tr>
  <tr>
    <td>接口个数 </td>
    <td>4路</td>
    <td>—</td>
    <td>4路</td>
    <td colspan="2">—</td>
    <td>4路</td>
  </tr>
  <tr>
    <td rowspan="5">输入PV电压 </td>
    <td> 每路输入电压范围 </td>
    <td>10&#126;60VDC</td>
    <td>—</td>
    <td>10&#126;60VDC</td>
    <td colspan="2">—</td>
    <td>10&#126;60VDC</td>
  </tr>
  <tr>
    <td>MPPT工作电压范围</td>
    <td>15&#126;55VDC</td>
    <td>—</td>
    <td>15&#126;55VDC</td>
    <td colspan="2">—</td>
    <td>15&#126;55VDC</td>
  </tr>
  <tr>
    <td>启动电压</td>
    <td>MPPT 启动 11 V ±1 V<br />唤醒工作 13 V ±1 V</td>
    <td>—</td>
    <td>MPPT 启动 11 V ±1 V<br />唤醒工作 13 V ±1 V</td>
    <td colspan="2">—</td>
    <td>MPPT 启动 11 V ±1 V<br />唤醒工作 13 V ±1 V</td>
  </tr>
  <tr>
    <td>MPPT满功率电压范围</td>
    <td>37-55VDC</td>
    <td>—</td>
    <td>37-55VDC</td>
    <td colspan="2">—</td>
    <td>37-55VDC</td>
  </tr>
  <tr>
    <td>MPPT个数</td>
    <td>4个</td>
    <td>—</td>
    <td>4个</td>
    <td colspan="2">—</td>
    <td>4个</td>
  </tr>
  <tr>
    <td rowspan="2">输入PV电流 </td>
    <td> 每路最大电流 </td>
    <td>20A±5%</td>
    <td>—</td>
    <td>20A±5%</td>
    <td colspan="2">—</td>
    <td>20A±5%</td>
  </tr>
  <tr>
    <td>MPPT短路电流</td>
    <td>22 A</td>
    <td>—</td>
    <td>22 A</td>
    <td colspan="2">—</td>
    <td>22 A</td>
  </tr>
  <tr>
    <td rowspan="2">输入PV功率 </td>
    <td> 最大输入功率 </td>
    <td>每路750W±5%，总共3000W±5%</td>
    <td>—</td>
    <td>每路750W±5%，总共3000W±5%</td>
    <td colspan="2">—</td>
    <td>每路750W±5%，总共3000W±5%</td>
  </tr>
  <tr>
    <td>MPPT效率</td>
    <td>静态MPPT效率：&gt;99%</td>
    <td>—</td>
    <td>静态MPPT效率：&gt;99%</td>
    <td colspan="2">—</td>
    <td>静态MPPT效率：&gt;99%</td>
  </tr>

  <tr>
    <td colspan="8" style={{ textAlign: 'center' }}>**内部电池包参数** </td>
  </tr>
  <tr>
    <td rowspan="8">电池参数</td>
    <td>电池类型 </td>
    <td colspan="2">磷酸铁锂半固态</td>
    <td colspan="4">普通磷酸铁锂</td>
  </tr>
  <tr>
    <td>电压范围 </td>
    <td colspan="6">电压范围：5.0&#126;6.9V；标称电压：6.4V</td>
  </tr>
  <tr>
    <td>标称容量(AH) </td>
    <td colspan="2">280Ah</td>
    <td colspan="2">315Ah</td>
    <td colspan="2">314Ah</td>
  </tr>
  <tr>
    <td>标称能量（Wh） </td>
    <td colspan="2">1792Wh</td>
    <td colspan="2">2016Wh</td>
    <td colspan="2">2009.6Wh</td>
  </tr>
  <tr>
    <td>循环次数(100%DoD) </td>
    <td colspan="6">25℃，≥8000（70%容量保持率）</td>
  </tr>
  <tr>
    <td>重量（kg） </td>
    <td colspan="2">11kg±0.5kg</td>
    <td colspan="2">11.3kg±0.5kg</td>
    <td colspan="2">11.5kg±0.5kg</td>
  </tr>
  <tr>
    <td>运行温度 </td>
    <td colspan="6">充电：0&#126;60℃<br />放电：-30&#126;60℃</td>
  </tr>
  <tr>
    <td>电芯尺寸 </td>
    <td colspan="2">174.2 × 71.7 × 207.1 mm</td>
    <td colspan="2">174.2 × 71.8 × 207 mm</td>
    <td colspan="2">174 × 71.75 × 206.8 mm</td>
  </tr>
  <tr>
    <td colspan="8" style={{ textAlign: 'center' }}>**电池包扩展接口** </td>
  </tr>
  <tr>
    <td>端口简述 </td>
    <td>输入制式</td>
    <td colspan="6">4pin，两个功率pin，两个信号pin。</td>
  </tr>
  <tr>
    <td>电池包扩展个数 </td>
    <td>扩展个数</td>
    <td colspan="6">1&#126;5个</td>
  </tr>
  <tr>
    <td rowspan="3">输入电压</td>
    <td>额定电压 </td>
    <td colspan="6">420V±3V/375V±3V</td>
  </tr>
  <tr>
    <td>额定电流 </td>
    <td colspan="6">15A±10%</td>
  </tr>
  <tr>
    <td>额定功率 </td>
    <td colspan="6">4500W±5%</td>
  </tr>

  <tr>
    <td colspan="8" style={{ textAlign: 'center' }}>**前面板特性：按键开关/指示灯** </td>
  </tr>
  <tr>
    <td rowspan="3">开关机按键</td>
    <td>开关机按键</td>
    <td colspan="6">可自动回弹开关</td>
  </tr>
  <tr>
    <td>按键逻辑</td>
    <td colspan="6">开机状态，长按2s按键，LED灯条执行关机动画，然后执行设备关机流程<br />关机状态下，长按2s按键，LED灯条执行开机动画，继续长按无其他反应。</td>
  </tr>
  <tr>
    <td>显示颜色</td>
    <td colspan="6">开关状态指示灯（开关按钮灯），故障时红色灯亮（BMS故障），正常运行绿色指示灯亮</td>
  </tr>
  <tr>
    <td rowspan="11">灯带显示</td>
    <td rowspan="3">显示灯带</td>
    <td colspan="6">红、蓝、绿三色。</td>
  </tr>
  <tr>
    <td colspan="6">可单独控制各灯，显示电量和动态效果。</td>
  </tr>
  <tr>
    <td colspan="6">支持调节灯光亮度。</td>
  </tr>
  <tr>
    <td rowspan="6">显示逻辑</td>
    <td colspan="6">待机：显示当前的SOC，按照百分比显示，从底部到顶部延伸。灯条为蓝色</td>
  </tr>
  <tr>
    <td colspan="6">放电：显示从SOC到底部（中间固定为SOC的值），整体动画时间为5s，动画时间少于2s时默认为2s时间，一直循环。灯条为蓝色</td>
  </tr>
  <tr>
    <td colspan="6">充电：显示从SOC到顶部的动画，整体动画时间为5s，动画时间少于2s时默认为2s时间，一直循环。灯条为绿色</td>
  </tr>
  <tr>
    <td colspan="6">开机：开机时显示从中间到两侧的动画，整体显示时间为2.5s，循环一次。灯条为蓝色</td>
  </tr>
  <tr>
    <td colspan="6">关机：关机时显示从两侧到中间的动画，整体显示时间为2.5s，循环一次。灯条为蓝色</td>
  </tr>
  <tr>
    <td colspan="6">故障：显示当前SOC，从底部到顶部延伸，优先级最高，灯条为红色</td>
  </tr>
            <tr>
    <td colspan="8" style={{ textAlign: 'center' }}>**通讯** </td>
  </tr>
  <tr>
    <td rowspan="3">外部通讯</td>
    <td>蓝牙</td>
    <td colspan="6">2.4G工作频率：2400MHz-2483.5MHz<br />无线标准：BLE5.0<br />发射功率：Max 20dBm</td>
  </tr>
  <tr>
    <td>WiFi</td>
    <td colspan="6">2.4G工作频率：2.412 GHz ～ 2.484 GHz<br />无线标准：IEEE 802.11 b/g/n/ax  <br />发射功率：802. 11b /11Mbps : 19. 5dBm ±2dB<br />802. 11g /54Mbps : 16. 5dBm±2 dB<br />802. 1ln20 /MCS7 : 16. 5dBm ±2 dB<br />802. 11n40 /MCS7 : 15.5dBm ±2 dB<br />802. 1lax/MCS9 : 14.5dBm ±2 dB<br />5G工作频率：5.180 GHz ～ 5.885 GHz<br />无线标准：IEEE 802.11 a/n/ac/ax<br />发射功率：802. 11a /54Mbps : 16. 5dBm±2dB<br />802. 1ln20 /MCS7 : 15. 5dBm±2 dB<br />802. 11n40 /MCS7 : 14. 5dBm ±2 dB<br />802. 11ac /VHT20 MCS7 : 15.5dBm± 2 dB<br />802. 11ax /HE20 MCS7:15.5dBm±2 dB</td>
  </tr>
  <tr>
    <td>LoRa</td>
    <td colspan="6">工作频率：868MHz   最大发射功率：+14dBm</td>
  </tr>
  <tr>
    <td colspan="8" style={{ textAlign: 'center' }}>**机械设计** </td>
  </tr>
  <tr>
    <td>重量</td>
    <td>重量</td>
    <td colspan="2">21.6kg±1kg</td>
    <td colspan="4">22kg±1kg</td>
  </tr>
  <tr>
    <td>安装</td>
    <td>安装方式</td>
    <td colspan="6">上下堆叠锁定，整体靠墙锁定，底座支撑脚调整水平</td>
  </tr>
  <tr>
    <td>外形尺寸规格</td>
    <td>产品尺寸</td>
    <td colspan="6">425 × 195 × 260 mm</td>
  </tr>
  <tr>
    <td colspan="8" style={{ textAlign: 'center' }}>**环境要求** </td>
  </tr>
  <tr>
    <td>存储环境温度</td>
    <td>存储温度</td>
    <td colspan="6">存储1个月：-20&#126;60℃<br />存储6个月：0&#126;40℃</td>
  </tr>
  <tr>
    <td>工作环境温度</td>
    <td>工作温度</td>
    <td colspan="6">充电：-20～55℃<br />放电：-20&#126;55℃<br />当电芯温度低于1℃时，电加热会启动并加热至5℃后停止，额定功率55W±5W，-20度环温条件，额定加热功率下，加热速率为5℃/50分钟。高温充放电降额详见截图内容</td>
  </tr>
  <tr>
    <td>工作环境湿度</td>
    <td>工作湿度</td>
    <td colspan="6">5%～90%RH</td>
  </tr>
  <tr>
    <td>冷却概述</td>
    <td>冷却条件</td>
    <td colspan="6">自然冷却</td>
  </tr>
  <tr>
    <td>海拔</td>
    <td>工作海拔</td>
    <td colspan="6">默认低于2000m，2000m以上进行降额，降额策略与高温降额相同</td>
  </tr>
  <tr>
    <td>防护</td>
    <td>防护等级</td>
    <td colspan="6">IP65(不包含离网输出口，离网输出口为IP54)</td>
  </tr>
  <tr>
    <td>工作噪声</td>
    <td>噪音测试</td>
    <td colspan="6">低于25dB（满载工况，半消声室，背景噪音≤18dB，测量距离1.0m）</td>
  </tr>

  <tr>
    <td colspan="8" style={{ textAlign: 'center' }}>**可靠性要求** </td>
  </tr>
  <tr>
    <td>环境与振动测试</td>
    <td>环境与振动测试</td>
    <td colspan="6">包含低温存储、高温存储、温度冲击试验、低温工作、高温工作、高低温循环工作、低气压、高温高湿、高温高湿（工作）、交变湿热、高温循环寿命、中性盐雾、倾倒测试、振动测试，详见可靠性测试计划。</td>
  </tr>
  <tr>
    <td rowspan="5">认证标准</td>
    <td>安规认证</td>
    <td colspan="6">IEC 62619<br />IEC/EN 62109-1/-2<br />EN  61000-6-1/-2-3-4<br />EN IEC 60730 附录M</td>
  </tr>
  <tr>
    <td>无线模块认证</td>
    <td colspan="6">无线EMC EN 301 489-1/-17/-52<br />RF  EN 301511, EN 301908-1/-13, EN62311</td>
  </tr>
  <tr>
    <td>电池运输认证</td>
    <td colspan="6">UN38.3+MSDS+空海运鉴定书</td>
  </tr>
  <tr>
    <td>RoSH认证</td>
    <td colspan="6">Rosh2.0，IEC 62321</td>
  </tr>
  <tr>
    <td>并网认证</td>
    <td colspan="2">EN50549-10（法国，荷兰），TOR Erzeuger:2022（奥地利）, C10/C11( 比利时)<br />VDE-AR-N 4105（德国）</td>
    <td>EN50549-10（法国，荷兰），TOR Erzeuger:2022（奥地利）, C10/C11( 比利时)，VDE-AR-N 4105（德国）</td>
    <td colspan="2">EN50549-10（法国，荷兰），TOR Erzeuger:2022（奥地利）, C10/C11( 比利时)<br />VDE-AR-N 4105（德国）</td>
    <td>EN50549-10（法国，荷兰），TOR Erzeuger:2022（奥地利）, C10/C11( 比利时)，VDE-AR-N 4105（德国）</td>
  </tr>
  <tr>
    <td colspan="8" style={{ textAlign: 'center' }}>**端子要求** </td>
  </tr>
  <tr>
    <td rowspan="3">ACGrid</td>
    <td>额定参数</td>
    <td colspan="6">AC230V，最大电流16A，过电压等级III</td>
  </tr>
  <tr>
    <td>防护等级</td>
    <td colspan="6">IP65</td>
  </tr>
  <tr>
    <td>其他要求</td>
    <td colspan="6">插头满足IEC62109的探针测试。</td>
  </tr>
  <tr>
    <td rowspan="3">ACOUT</td>
    <td>额定参数</td>
    <td colspan="6">AC250V，最大电流16A，过电压等级II</td>
  </tr>
  <tr>
    <td>防护等级</td>
    <td colspan="6">无。</td>
  </tr>
  <tr>
    <td>其他要求</td>
    <td colspan="6">采用1个CCE7/4欧规插座，支持IP54防护</td>
  </tr>
  <tr>
    <td rowspan="3">PV输入端子</td>
    <td>额定参数</td>
    <td>额定电压60V，额定电流16A，过电压等级II</td>
    <td>—（直流光伏输入不可用）</td>
    <td>额定电压60V，额定电流16A，过电压等级II</td>
    <td colspan="2">—（直流光伏输入不可用）</td>
    <td>额定电压60V，额定电流16A，过电压等级II</td>
  </tr>
  <tr>
    <td>防护等级</td>
    <td>IP65</td>
    <td>—（直流光伏输入不可用）</td>
    <td>IP65</td>
    <td colspan="2">—（直流光伏输入不可用）</td>
    <td>IP65</td>
  </tr>
  <tr>
    <td>其他要求</td>
    <td>采用MC4端子</td>
    <td>—（直流光伏输入不可用）</td>
    <td>采用MC4端子</td>
    <td colspan="2">—（直流光伏输入不可用）</td>
    <td>采用MC4端子</td>
  </tr>
  <tr>
    <td rowspan="3">电池包扩展端子</td>
    <td>额定参数</td>
    <td colspan="6">两个功率线，功率线额定电压500V，额定电流10A。两个信号线，额定电压为5V，额定电流为10mA。</td>
  </tr>
  <tr>
    <td>防护等级</td>
    <td colspan="6">IP65</td>
  </tr>
  <tr>
    <td>其他要求</td>
    <td colspan="6">方便进行堆叠,满足IEC62109的探针测试要求。</td>
  </tr>
  <tr>
    <td colspan="8" style={{ textAlign: 'center' }}>**配件要求** </td>
  </tr>
  <tr>
    <td colspan="2">配件要求</td>
    <td colspan="6">并网 AC 连接线 1 根，3 × 2.5 mm²，长 3 m。</td>
  </tr>
</tbody></table>

</details>

## 3600 系列（待售）

<details className="spec-details">
<summary>查看技术参数</summary>

<table><thead>
  <tr>
    <th colspan="2"> 型号 </th>
    <th>SolidFlex 3600（待售）</th>
    <th>SolidFlex 3600 AC（待售）</th>
    <th>PowerFlex 3600（待售）</th>
    <th>PowerFlex 3600 Pro（待售）</th>
    <th>SolidFlex 3600 Pro（待售）</th>
  </tr>
</thead><tbody>

  <tr>
    <td colspan="7" style={{ textAlign: 'center' }}>**系统输入特性-AC输出** </td>
  </tr>
  <tr>
    <td rowspan="9">AC输出-并网 </td>
    <td>输出制式 </td>
    <td>待确认</td>
    <td>230V AC单相，L/N/PE</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>额定输出电压 </td>
    <td>待确认</td>
    <td>230V±5%</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>输出电压范围 </td>
    <td>待确认</td>
    <td>184-253V a.c.</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>额定输出电流 </td>
    <td>待确认</td>
    <td>16A±10%</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td> 最大输出电流 </td>
    <td>待确认</td>
    <td>20A±10%（AC耦合工况下）</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td> 额定输出频率 </td>
    <td>待确认</td>
    <td>50Hz±0.5Hz</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td> 额定输出功率 </td>
    <td>待确认</td>
    <td>3680W±10%（出厂默认800W）</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>最大输出功率  </td>
    <td>待确认</td>
    <td>4600W±10%（AC耦合工况下）</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>功率因数（PF） </td>
    <td>待确认</td>
    <td>额定功率下PF＞0.99，0.8lagging&#126;0.8leading范围内连续可调</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td rowspan="9">AC输出-离网 </td>
    <td>输出制式 </td>
    <td>待确认</td>
    <td>230V AC单相，L/N/PE</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>额定输出电压 </td>
    <td>待确认</td>
    <td>230V±5%</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>额定输出电流 </td>
    <td>待确认</td>
    <td>16A±10%</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>过流保护 </td>
    <td>待确认</td>
    <td>21A, 200ms</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td> 额定输出频率 </td>
    <td>待确认</td>
    <td>50Hz±0.5Hz</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td> 功率因数（PF） </td>
    <td>待确认</td>
    <td>0.8&#126;1.0，兼容阻性负载和感性负载</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td> 最大可持续输出有功功率 </td>
    <td>待确认</td>
    <td>单主机最大输出2000W<br />1+1组合（4度电）及以上最大输出3680W<br />偏差值±10%<br />（出厂默认3680W）</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>过载输出策略  </td>
    <td>待确认</td>
    <td>3750W&#126;4000W，支持30s过载输出，随后自动降额至3680W稳态输出或触发过流保护（基于是否开启升维驱动）；<br />4000W&#126;4600W，支持15s过载输出，随后自动降额至3680W稳态输出或触发过流保护（基于是否开启升维驱动）；<br />超过4600W以上功率，100ms后自动降额或触发过流保护（基于是否开启升维驱动，出厂默认关闭）<br />单主机工况输出功率受单个电池包最大放电能力限制</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>EPS输出  </td>
    <td>待确认</td>
    <td>切换时间＜10ms，最大输出功率3680W</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td colspan="7" style={{ textAlign: 'center' }}>**系统输入特性-AC输入** </td>
  </tr>
  <tr>
    <td rowspan="6">AC输入 </td>
    <td> 额定输入电压 </td>
    <td>待确认</td>
    <td>220 V / 230 V / 240 V</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td> 输入电压范围 </td>
    <td>待确认</td>
    <td>184–253 V AC</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td> 额定输入频率 </td>
    <td>待确认</td>
    <td>50 Hz ±0.5 Hz</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td> 额定输入电流 </td>
    <td>待确认</td>
    <td>16 A ±10%</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td> 最大输入电流 </td>
    <td>待确认</td>
    <td>20 A ±5%（EPS 带载工况）</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td> 最大可持续输入功率 </td>
    <td>待确认</td>
    <td>单主机最大 2000 W<br />1+1 组合及以上最大 3680 W<br />偏差 ±10%，出厂默认 1200 W</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td rowspan="4">AC耦合输入/输出（通过离网插座） </td>
    <td> 额定输入电压 </td>
    <td>待确认</td>
    <td>230V±5%</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td> 额定输入电流</td>
    <td>待确认</td>
    <td>最大输入电流：并网：16A±10%<br />离网：5.3A±10%</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td> 额定输入频率</td>
    <td>待确认</td>
    <td>50Hz±0.5Hz</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>输入功率</td>
    <td>待确认</td>
    <td>并网最大 3680 W ±10%（与 PV-IN AC 共享 4600 W）<br />离网额定 1200 W ±10%</td>
    <td colspan="3">待确认</td>
  </tr>

  <tr>
    <td colspan="7" style={{ textAlign: 'center' }}>**系统输入特性-PV输入** </td>
  </tr>
  <tr>
    <td rowspan="3">端口简述 </td>
    <td> 输入制式 </td>
    <td>待确认</td>
    <td>无直流光伏输入，见 PV-IN AC 接口说明。</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>接口类型 </td>
    <td>待确认</td>
    <td>—</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>接口个数 </td>
    <td>待确认</td>
    <td>—</td>
    <td colspan="3">待确认</td>
  </tr>
                    
  <tr>
    <td rowspan="5">输入PV电压 </td>
    <td> 每路输入电压范围 </td>
    <td>待确认</td>
    <td>—</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>MPPT工作电压范围</td>
    <td>待确认</td>
    <td>—</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>启动电压</td>
    <td>待确认</td>
    <td>—</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>MPPT满功率电压范围</td>
    <td>待确认</td>
    <td>—</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>MPPT个数</td>
    <td>待确认</td>
    <td>—</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td rowspan="3">输入PV电流 </td>
    <td> 每路最大电流 </td>
    <td>待确认</td>
    <td>—</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>每路额定电流</td>
    <td>待确认</td>
    <td>—</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>MPPT短路电流</td>
    <td>待确认</td>
    <td>—</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td rowspan="2">输入PV功率 </td>
    <td> 最大输入功率 </td>
    <td>待确认</td>
    <td>—</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>MPPT效率</td>
    <td>待确认</td>
    <td>—</td>
    <td colspan="3">待确认</td>
  </tr>

  <tr>
    <td colspan="7" style={{ textAlign: 'center' }}>**内部电池包参数** </td>
  </tr>
  <tr>
    <td rowspan="8">电池参数</td>
    <td>电池类型 </td>
    <td>待确认</td>
    <td>磷酸铁锂半固态</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>电压范围 </td>
    <td>待确认</td>
    <td>电压范围：10.0&#126;13.8V；标称电压：12.8V</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>标称容量(AH) </td>
    <td>待确认</td>
    <td>314Ah</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>标称能量（Wh） </td>
    <td>待确认</td>
    <td>4019.2Wh</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>循环次数(100%DoD) </td>
    <td>待确认</td>
    <td>25℃，0.5C充放，≥8000次（70%容量保持率）</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>重量（kg） </td>
    <td colspan="5">待确认</td>
  </tr>
  <tr>
    <td>运行温度 </td>
    <td>待确认</td>
    <td>充电：0&#126;60℃<br />放电：-30&#126;60℃</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>电芯尺寸 </td>
    <td colspan="5">待确认</td>
  </tr>
  <tr>
    <td colspan="7" style={{ textAlign: 'center' }}>**电池包扩展接口** </td>
  </tr>
  <tr>
    <td>端口简述 </td>
    <td>输入制式</td>
    <td>待确认</td>
    <td>4pin，两个功率pin，两个信号pin。</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>电池包扩展个数 </td>
    <td>扩展个数</td>
    <td>待确认</td>
    <td>支持扩展1-5（不限制电池包型号）</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td rowspan="3">输入电压</td>
    <td>额定电压 </td>
    <td>待确认</td>
    <td>充电额定输入 425 V ±3 V<br />放电额定输出 375 V ±3 V</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>额定电流 </td>
    <td>待确认</td>
    <td>最大输入／输出均为 20 A ±10%</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>额定功率 </td>
    <td>待确认</td>
    <td>最大输入／输出均为 7000 W ±10%</td>
    <td colspan="3">待确认</td>
  </tr>

  <tr>
    <td colspan="7" style={{ textAlign: 'center' }}>**前面板特性：按键开关/指示灯** </td>
  </tr>
  <tr>
    <td rowspan="3">开关机按键</td>
    <td>开关机按键</td>
    <td>待确认</td>
    <td>可自动回弹开关</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>按键逻辑</td>
    <td>待确认</td>
    <td>开机状态，长按2s按键，执行关机流程，完全掉电后指示灯熄灭。<br />关机状态下，长按2s按键，指示灯亮起。</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>显示颜色</td>
    <td>待确认</td>
    <td>开关状态指示灯（开关按钮灯），故障时红色灯亮，正常运行绿色指示灯亮</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td rowspan="11">灯带显示</td>
    <td rowspan="3">显示灯带</td>
    <td>待确认</td>
    <td>红、蓝、绿三色。</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>待确认</td>
    <td>20 颗灯珠，每颗代表 5% 电量，可单独控制。</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>待确认</td>
    <td>支持调节灯光亮度。</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td rowspan="8">显示逻辑</td>
    <td>待确认</td>
    <td>待机时以蓝色灯条显示当前电量。</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>待确认</td>
    <td>放电时蓝灯从当前电量向下逐步熄灭。</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>待确认</td>
    <td>充电时绿灯从当前电量向上点亮至满电刻度。</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>待确认</td>
    <td>启动时蓝灯从中心向两端点亮。</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>待确认</td>
    <td>关机时蓝灯由两端向中心收拢后熄灭。</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td colspan="5">待确认</td>
  </tr>
  <tr>
    <td colspan="5">待确认</td>
  </tr>
  <tr>
    <td>待确认</td>
    <td>故障时，当前电量对应的灯珠常亮红色。</td>
    <td colspan="3">待确认</td>
  </tr>
            <tr>
    <td colspan="7" style={{ textAlign: 'center' }}>**通讯** </td>
  </tr>
  <tr>
    <td rowspan="4">外部通讯</td>
    <td>蓝牙</td>
    <td>待确认</td>
    <td>2.4G工作频率：2400MHz-2483.5MHz<br />无线标准：BLE5.0<br />发射功率：Max 20dBm</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>WiFi</td>
    <td>待确认</td>
    <td>2.4G工作频率：2.412 GHz ～ 2.484 GHz<br />无线标准：IEEE 802.11 b/g/n/ax  <br />发射功率：802. 11b /11Mbps : 19. 5dBm ±2dB<br />802. 11g /54Mbps : 16. 5dBm±2 dB<br />802. 1ln20 /MCS7 : 16. 5dBm ±2 dB<br />802. 11n40 /MCS7 : 15.5dBm ±2 dB<br />802. 1lax/MCS9 : 14.5dBm ±2 dB<br />5G工作频率：5.180 GHz ～ 5.885 GHz<br />无线标准：IEEE 802.11 a/n/ac/ax<br />发射功率：802. 11a /54Mbps : 16. 5dBm±2dB<br />802. 1ln20 /MCS7 : 15. 5dBm±2 dB<br />802. 11n40 /MCS7 : 14. 5dBm ±2 dB<br />802. 11ac /VHT20 MCS7 : 15.5dBm± 2 dB<br />802. 11ax /HE20 MCS7:15.5dBm±2 dB</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>LoRa</td>
    <td>待确认</td>
    <td>支持 LoRa，频率和发射功率待确认。</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>4G(选配)</td>
    <td colspan="5">待确认</td>
  </tr>

  <tr>
    <td colspan="7" style={{ textAlign: 'center' }}>**机械设计** </td>
  </tr>
  <tr>
    <td>重量</td>
    <td>重量</td>
    <td>待确认</td>
    <td>34.5kg±1kg</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>安装</td>
    <td>安装方式</td>
    <td>待确认</td>
    <td>上下堆叠锁定，整体靠墙锁定，底座支撑脚调整水平</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>外形尺寸规格</td>
    <td>产品尺寸</td>
    <td>待确认</td>
    <td>425 × 260 × 300 mm</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td colspan="7" style={{ textAlign: 'center' }}>**环境要求** </td>
  </tr>
  <tr>
    <td>存储环境温度</td>
    <td>存储温度</td>
    <td>待确认</td>
    <td>存储1个月：-20～60℃<br />存储6个月：0～40℃</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>工作环境温度</td>
    <td>工作温度</td>
    <td>待确认</td>
    <td>充电：-20～55℃<br />放电：-20&#126;55℃<br />当电芯温度低于1℃时，电加热会启动并加热至5℃后停止，额定功率110W±10W，-20度环温条件，额定加热功率下，加热速率为5℃/50分钟。</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>工作环境湿度</td>
    <td>工作湿度</td>
    <td>待确认</td>
    <td>5%～90%RH</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>冷却概述</td>
    <td>冷却条件</td>
    <td>待确认</td>
    <td>自然冷却</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>海拔</td>
    <td>工作海拔</td>
    <td>待确认</td>
    <td>最大4000m，2000m以上进行降额，降额策略与高温降额相同</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>防护</td>
    <td>防护等级</td>
    <td>待确认</td>
    <td>IP66(不包含离网输出口，离网输出口为IP54)</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>工作噪声</td>
    <td>噪音测试</td>
    <td>待确认</td>
    <td>低于25dB（满载工况，半消声室，背景噪音≤18dB，测量距离1.0m）</td>
    <td colspan="3">待确认</td>
  </tr>

  <tr>
    <td colspan="7" style={{ textAlign: 'center' }}>**可靠性要求** </td>
  </tr>
  <tr>
    <td>环境与振动测试</td>
    <td>环境与振动测试</td>
    <td>待确认</td>
    <td>包含低温存储、高温存储、温度冲击试验、低温工作、高温工作、高低温循环工作、低气压、高温高湿、高温高湿（工作）、交变湿热、高温循环寿命、中性盐雾、倾倒测试、振动测试，详见DV可靠性测试计划。</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td rowspan="5">认证标准</td>
    <td>安规认证</td>
    <td>待确认</td>
    <td>IEC 62619<br />IEC/EN 62109-1/-2<br />EN  61000-6-1/-2-3-4<br />EN IEC 60730 附录M</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>无线模块认证</td>
    <td>待确认</td>
    <td>无线EMC EN 301 489-1/-17/-52<br />RF  EN 301511, EN 301908-1/-13, EN62311</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>电池运输认证</td>
    <td>待确认</td>
    <td>UN38.3+MSDS+空海运鉴定书</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>RoSH认证</td>
    <td>待确认</td>
    <td>Rosh2.0，IEC 62321</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>并网认证</td>
    <td>待确认</td>
    <td>EN50549-10（法国，荷兰），C10/C11( 比利时)，VDE-AR-N 4105（德国）</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td colspan="7" style={{ textAlign: 'center' }}>**端子要求** </td>
  </tr>
  <tr>
    <td rowspan="3">ACGrid</td>
    <td>额定参数</td>
    <td>待确认</td>
    <td>AC230V，最大电流25A，过电压等级III</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>防护等级</td>
    <td>待确认</td>
    <td>IP66</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>其他要求</td>
    <td>待确认</td>
    <td>插头满足IEC62109的探针测试。</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td rowspan="3">ACOUT</td>
    <td>额定参数</td>
    <td>待确认</td>
    <td>AC250V，最大电流16A，过电压等级II</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>防护等级</td>
    <td>待确认</td>
    <td>无。</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>其他要求</td>
    <td>待确认</td>
    <td>采用1个CCE7/4欧规插座，支持IP54防护</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td rowspan="3">PV输入端子</td>
    <td>额定参数</td>
    <td>待确认</td>
    <td>—（直流光伏输入不可用）</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>防护等级</td>
    <td>待确认</td>
    <td>—（直流光伏输入不可用）</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>其他要求</td>
    <td>待确认</td>
    <td>—（直流光伏输入不可用）</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td rowspan="3">电池包扩展端子</td>
    <td>额定参数</td>
    <td>待确认</td>
    <td>两个功率线，功率线额定电压500V，额定电流20A。两个信号线，额定电压为5V，额定电流为10mA。</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>防护等级</td>
    <td>待确认</td>
    <td>IP66</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td>其他要求</td>
    <td>待确认</td>
    <td>方便进行堆叠,满足IEC62109的探针测试要求。</td>
    <td colspan="3">待确认</td>
  </tr>
  <tr>
    <td colspan="7" style={{ textAlign: 'center' }}>**配件要求** </td>
  </tr>
  <tr>
    <td colspan="2">配件要求</td>
    <td>待确认</td>
    <td>并网 AC 连接线 1 根，3 × 2.5 mm²，长 3 m。</td>
    <td colspan="3">待确认</td>
  </tr>
</tbody></table>

</details>


