# 📦 [模块名] — STM32F103C8T6

> **一句话说明这个模块做什么，以及它能用在哪个场景**
>
> 示例：*基于 HC-SR04 的超声波测距模块，精度 ±1cm，适用于电赛避障/测距题目*

---

## 📋 模块信息

| 项目 | 内容 |
|------|------|
| 主控 | STM32F103C8T6 |
| 外设接口 | I2C / SPI / UART / GPIO（按实际填写）|
| 依赖库 | HAL 库（STM32CubeIDE 自带）|
| 测试状态 | ✅ 硬件验证通过 |
| 作者 | WZL Embedded |

---

## 🔌 接线方式

| 模块引脚 | STM32 引脚 | 说明 |
|---------|-----------|------|
| VCC     | 3.3V / 5V | 注意电平，按模块手册确认 |
| GND     | GND       | |
| [信号脚] | [PA0 等]  | 具体说明 |

> ⚠️ **注意事项**：在这里写特别需要注意的接线问题，比如电平转换、上拉电阻等

---

## ⚙️ CubeMX 配置

> 打开 `.ioc` 文件即可看到完整配置，以下是关键参数说明

- **时钟**：HSE 8MHz → PLL → 72MHz 系统时钟
- **外设**：[比如 I2C1，Speed: 400kHz]
- **其他**：[比如 DMA 配置、中断优先级]

---

## 📂 核心文件说明

```
Core/
├── Inc/
│   └── xxx.h          # 模块头文件，包含函数声明和配置宏
└── Src/
    ├── main.c          # 示例使用方法在此文件
    └── xxx.c          # 模块核心实现（/* WZL MODULE START/END */ 之间）
```

---

## 🔧 移植到你的工程（3步）

**第 1 步**：复制文件
```
将 Core/Inc/xxx.h 复制到你工程的 Core/Inc/
将 Core/Src/xxx.c 复制到你工程的 Core/Src/
```

**第 2 步**：在你的工程中包含头文件
```c
#include "xxx.h"
```

**第 3 步**：在 `main.c` 中调用初始化和功能函数
```c
// 初始化
XXX_Init();

// 主循环中使用
while (1) {
    float result = XXX_GetValue();
    // 使用 result...
}
```

---

## 📖 API 说明

```c
/**
 * @brief  模块初始化
 * @param  无
 * @retval 无
 */
void XXX_Init(void);

/**
 * @brief  获取数据
 * @param  无
 * @retval float 类型返回值，单位：xxx
 */
float XXX_GetValue(void);
```

---

## 💻 示例代码

```c
#include "xxx.h"

int main(void) {
    HAL_Init();
    SystemClock_Config();

    XXX_Init();  // 初始化模块

    while (1) {
        float val = XXX_GetValue();
        printf("Value: %.2f\r\n", val);
        HAL_Delay(100);
    }
}
```

---

## ❓ 常见问题

**Q：初始化失败 / 没有反应？**
> A：检查接线是否正确，确认 VCC 电压符合模块要求

**Q：数据不稳定 / 跳变？**
> A：尝试增加软件滤波，或检查电源去耦电容

**Q：移植后编译报错？**
> A：确认已在 STM32CubeMX 中使能对应外设，并重新生成代码

---

## 📝 版本记录

| 版本 | 日期 | 说明 |
|------|------|------|
| v1.0 | 2026-xx-xx | 初始版本 |

---

<div align="center">
<sub>WZL Embedded · <a href="https://github.com/WZLEmbedded/stm32f103-toolkit">返回主仓库</a></sub>
</div>
