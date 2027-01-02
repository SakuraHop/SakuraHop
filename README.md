<div align="center">

# Hi, I'm Lucien LockRidge (`@SakuraHop`)

**Embedded Systems · Robotics · Full-Stack Hardware Engineering**  
**嵌入式系统 · 机器人控制 · 机电软硬件全栈工程**

![Focus](https://img.shields.io/badge/Focus-Embedded_%26_Robotics-0F766E?style=flat-square)
![Location](https://img.shields.io/badge/Location-Guangdong%2C_China-1D4ED8?style=flat-square)
![Stack](https://img.shields.io/badge/Stack-STM32_%7C_MSPM0_%7C_Linux_%7C_PCB_%7C_CAD-334155?style=flat-square)
![Status](https://img.shields.io/badge/Status-Open_to_Opportunities-15803D?style=flat-square)
[![Email](https://img.shields.io/badge/Email-liuluoqi520%40gmail.com-B91C1C?style=flat-square)](mailto:liuluoqi520@gmail.com)

</div>

---

## About Me / 关于我

I build end-to-end embedded and robotic systems — from schematics, 4-layer PCBs, mechanical CAD, and thermal simulation to real-time MCU firmware, closed-loop motion control, and edge vision deployment.

专注于**从硬件到软件的完整工程闭环**：覆盖原理图与多层 PCB 设计、机械结构与散热仿真、MCU 实时固件、闭环运动控制及端侧视觉部署。

- **Hardware → Firmware → Control → Vision**: Comfortable owning an entire prototype from bare board bring-up to field commissioning.
- **Engineering Discipline**: Versioned BOMs, explicit communication protocols, reproducible builds, and hardware bring-up checklists.
- **Looking For**: Embedded Firmware / Hardware / Robotics Engineering internships, full-time roles, and open-source hardware collaborations.

---

## Featured Open-Source Projects / 开源代表项目

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/SakuraHop/explorer-eod-rescue-robot">Explorer EOD &amp; Rescue Robot</a></h3>
      <p><b>2025 广东省工科大学生实验综合技能竞赛 · 省一等奖</b></p>
      <p>全自主排爆反恐救援机器人完整开源工程（固件 + 视觉 + PCB + 机械模型）。</p>
      <ul>
        <li><b>Core:</b> <code>STM32F407VET6</code> + 双 <code>OpenMV</code> + <code>K230</code> 三分类量化检测</li>
        <li><b>Control:</b> <code>HWT101</code> 航向角/角速度串级 PID + GMR 编码器里程分段越障 + 5-DoF 机械臂抓取</li>
        <li><b>Hardware:</b> 自研主控板、机械臂供电板、串口转接板（EasyEDA）与 SolidWorks 整机结构</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/SakuraHop/2026-nuedc-h-balanced-ball-vehicle">Vehicle-Mounted Ball Balancing System</a></h3>
      <p><b>2026 全国大学生电子设计竞赛广东赛区 H 题 · 省一等奖</b></p>
      <p>移动底盘上的钢球视觉定位、连杆摆杆平衡与路径循迹协同控制系统。</p>
      <ul>
        <li><b>Core:</b> <code>TI MSPM0</code> 主控 + <code>MaixCAM2</code> + <code>YOLO11</code> 钢球实时检测</li>
        <li><b>Control:</b> 视觉位置环 → 摆杆姿态环 → 无刷电机执行机构；8 路灰度循迹 + IMU 偏航反馈</li>
        <li><b>Link:</b> <code>UART4</code> 12 字节帧协议（含静态校验）+ <code>RTSP / UDP</code> 实时图传与工程审计</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/SakuraHop/Cardputer-EMB">Cardputer-EMB</a></h3>
      <p><b>便携式嵌入式调试终端 · EVT-G4</b></p>
      <p>把波形显示、PID 调参和 CAN 调试带到车旁。掌机桌面和 VOFA-Pocket 可在电脑上独立演示。</p>
      <ul>
        <li><b>Hardware:</b> Radxa ZERO 3W、CH32X035、56 键矩阵，93 × 66 mm 四层双面装配载板</li>
        <li><b>Software:</b> <a href="https://github.com/SakuraHop/Cardputer-EMB/tree/main/software">掌机桌面与 VOFA-Pocket</a> · <a href="https://github.com/SakuraHop/Cardputer-EMB/tree/main/firmware">v1.2 键盘固件与版本说明</a></li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/SakuraHop/Cardputer-EMB/tree/main/hardware/cap-rf-sentinel">RF-Sentinel-CAP</a></h3>
      <p><b>无人机探测卡带 · EVT-B + R5</b></p>
      <p>为 Cardputer-EMB 设计的射频扩展。主机端解析公开运行识别广播，卡带与主机待实物联调。</p>
      <ul>
        <li><b>Hardware:</b> 双 ESP32-C5 与 E80，四层射频板和可拆卸天线仓，完成 45 组供电与控制仿真</li>
        <li><b>Drone ID:</b> <a href="https://github.com/SakuraHop/Cardputer-EMB/blob/main/software/cardputer-launcher/DRONE_ID.md">OpenDroneID 与 GB 46750 部分字段解析</a>，15 项离线测试通过</li>
      </ul>
    </td>
  </tr>
</table>

---

## Currently Building / 进行中的自研项目 (WIP · Private)

| Project | Stage | Architecture & Highlights |
| :--- | :---: | :--- |
| **Mini AS/RS** | `Phase 0 · Frozen` | 面向个人焊接工作台的 120 格桌面微型自动化立体元器件库；`CoreXY` + `ESP32-S3` + `3× TMC2209` 静音驱动 + A/B 双工位乒乓 0 秒换料，规划立创扫码入库、BOM 联动与离线 3D 交互预览。 |
| **Arm Rescue Robot 2026** | `Active Dev` | 新一代竞赛机器人车臂协同架构与精简通信协议迭代。 |

---

## Tech Stack / 技术栈

| Domain | Tools & Technologies |
| :--- | :--- |
| **MCU & Embedded Linux** | `STM32` (`F4`) · `TI MSPM0` · `ESP32-S3` · `CH32X035` · `Radxa ZERO 3W (Linux)` · `FreeRTOS` |
| **Languages & Buses** | `C` · `C++` · `Python` · `UART` · `CAN` · `I²C` · `SPI` · `PWM` · `TIM Encoder` · `RTSP / UDP` |
| **Control & Edge Vision** | `Cascade PID` · `BLDC` · `Stepper (TMC2209)` · `OpenMV` · `K230` · `MaixCAM2` · `YOLO11` |
| **PCB & Mechanical / CAE** | `Altium Designer` · `Cadence OrCAD / Allegro` · `EasyEDA Pro` · `SolidWorks` · `Ansys Icepak (CFD)` |
| **Workflow & Tooling** | `Git / GitHub` · `Keil MDK` · `VS Code` · `VOFA+` · `Logic Analyzer / Oscilloscope Bring-up` |

---

<div align="center">
  <sub>Hardware prototypes, firmware bring-up logs, and robotics engineering — built with care in Guangdong.</sub>
</div>
