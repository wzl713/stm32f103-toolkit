<div align="center">

# ⚡ STM32F103C8T6 Module Toolkit

**电赛常用嵌入式模块库 — 开箱即用，直接移植**

[![MCU](https://img.shields.io/badge/MCU-STM32F103C8T6-blue?style=flat-square&logo=stmicroelectronics)](https://www.st.com)
[![IDE](https://img.shields.io/badge/IDE-STM32CubeIDE-brightgreen?style=flat-square)](https://www.st.com/en/development-tools/stm32cubeide.html)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](LICENSE)
[![For](https://img.shields.io/badge/For-电子设计竞赛-red?style=flat-square)]()

> Clone it. Wire it. Flash it. Done.
> 专为电赛设计，每个模块独立可用，3分钟完成移植。

**[B站](https://space.bilibili.com/YOUR_UID) · [小红书](https://www.xiaohongshu.com/user/profile/YOUR_ID) · [联系我](#)**

</div>

---

## 📦 模块列表

### 🔴 基础必备模块

| # | 模块名 | 功能描述 | 状态 |
|---|--------|---------|------|
| 01 | [OLED_SSD1306](./01_OLED_SSD1306/) | I2C OLED 显示，支持字符/数字/自定义图案 | ✅ 已完成 |
| 02 | [UART_Debug](./02_UART_Debug/) | 串口重定向 printf，支持格式化输出 | ✅ 已完成 |
| 03 | [ADC_MultiChannel](./03_ADC_MultiChannel/) | 多通道 ADC 采样，DMA 方式读取 | ✅ 已完成 |
| 04 | [PWM_Output](./04_PWM_Output/) | 定时器 PWM 输出，可调频率和占空比 | ✅ 已完成 |
| 05 | [Key_EXTI](./05_Key_EXTI/) | 按键外部中断，带消抖处理 | ✅ 已完成 |

### 🟡 运动控制模块

| # | 模块名 | 功能描述 | 状态 |
|---|--------|---------|------|
| 06 | [Encoder_Speed](./06_Encoder_Speed/) | 编码器测速，定时器编码器模式 | ✅ 已完成 |
| 07 | [PID_Controller](./07_PID_Controller/) | 位置式/增量式 PID，参数可调 | ✅ 已完成 |
| 08 | [Motor_TB6612](./08_Motor_TB6612/) | TB6612FNG 电机驱动，支持正反转调速 | ✅ 已完成 |
| 09 | [Servo_Control](./09_Servo_Control/) | 舵机控制，角度精确输出 | 🚧 开发中 |
| 10 | [MPU6050_IMU](./10_MPU6050_IMU/) | 姿态传感器，输出Roll/Pitch/Yaw | 🚧 开发中 |

### 🟢 传感器 & 通信模块

| # | 模块名 | 功能描述 | 状态 |
|---|--------|---------|------|
| 11 | [Ultrasonic_HC_SR04](./11_Ultrasonic_HC_SR04/) | 超声波测距，精度 ±1cm | 📋 计划中 |
| 12 | [Bluetooth_HC05](./12_Bluetooth_HC05/) | 蓝牙串口透传，AT指令配置 | 📋 计划中 |
| 13 | [NRF24L01_Wireless](./13_NRF24L01_Wireless/) | 2.4G 无线通信，收发双模 | 📋 计划中 |
| 14 | [INA219_Current](./14_INA219_Current/) | 电流/电压/功率检测 | 📋 计划中 |
| 15 | [DAC_Waveform](./15_DAC_Waveform/) | DAC 波形发生，正弦/方波/三角波 | 📋 计划中 |

---

## 🚀 快速上手

### 环境要求

- STM32CubeIDE `≥ 1.12.0`
- STM32F103C8T6 开发板（Blue Pill）
- ST-Link V2 烧录器

### 使用步骤

```bash
# 1. Clone 仓库
git clone https://github.com/WZLEmbedded/stm32f103-toolkit.git

# 2. 打开 STM32CubeIDE
#    File → Import → Existing Projects into Workspace
#    选择对应模块文件夹

# 3. 按模块 README 完成接线

# 4. Build → Flash → 完成
```

### 移植到你自己的工程

每个模块的核心文件都在 `Core/Src/` 和 `Core/Inc/` 下，标注了 `/* WZL MODULE START */` 和 `/* WZL MODULE END */`，直接复制这部分到你的工程即可。

---

## 📁 仓库结构

```
stm32f103-toolkit/
├── 01_OLED_SSD1306/
│   ├── Core/
│   │   ├── Inc/          # 头文件
│   │   └── Src/          # 源文件（含模块核心代码）
│   ├── .ioc              # CubeMX 配置文件
│   └── README.md         # 模块说明（接线/移植/注意事项）
├── 02_UART_Debug/
│   └── ...
├── ...
└── README.md             # 本文件
```

---

## 🔧 硬件信息

| 项目 | 规格 |
|------|------|
| 主控 | STM32F103C8T6 |
| 主频 | 72 MHz |
| Flash | 64 KB |
| RAM | 20 KB |
| 开发板 | Blue Pill |
| 烧录方式 | ST-Link V2 / USB DFU |

---

## 📝 开发规范

- 所有模块基于 **HAL 库**开发，不使用寄存器直接操作
- 核心功能封装为独立函数，接口清晰
- 关键代码有中文注释
- 每个模块提供 `README.md` 含接线图、移植说明、常见问题

---

## 📮 关于作者

**WZL Embedded** — 电子信息专业在读，专注嵌入式开源工具

> 做这个仓库的初衷很简单：电赛的时候找了很多代码，要么跑不起来，要么移植麻烦。干脆自己做一套，开箱即用的那种。

- 📺 B站：[WZL Embedded](https://space.bilibili.com/3546914723203833?spm_id_from=333.1007.0.0)
- 📕 小红书：[WZL Embedded](https://www.xiaohongshu.com/user/profile/68527b0d000000001d008a43)
- ⭐ 如果这个仓库帮到你了，点个 Star 是最大的支持

---

## 📄 License

[MIT License](LICENSE) — 可以随意用，包括比赛用，不用注明来源（但你愿意的话我很开心）

---

<div align="center">
<sub>Made with ☕ and lots of debugging sessions · WZL Embedded</sub>
</div>
