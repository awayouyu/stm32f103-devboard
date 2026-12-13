# 引脚分配

> 依据 v1.0 原理图整理，最终以原理图为准；改动硬件后请同步更新本表。

## 电源

| 网络 | 来源 | 说明 |
| --- | --- | --- |
| +12V | DC 接口 / 接线端子 | Buck 输入 |
| +5V | Type-C VBUS、Buck 输出 | 合路后供 LDO 与外设 |
| +3.3V | LDO | MCU 与数字外设 |
| VREF+ | TL431 | 2.5V ADC 基准 |

## 主控

| 功能 | 引脚 | 说明 |
| --- | --- | --- |
| 晶振 | OSC_IN / OSC_OUT | 8MHz |
| 低速晶振 | OSC32_IN / OSC32_OUT | 32.768kHz |
| 复位 | NRST | 按键 + 100nF |
| 启动 | BOOT0 / BOOT1 | 排针选择，BOOT1 接地 |
| 后备电源 | VBAT | CR1220 经 BAT54C |

## 外设接口

| 功能 | 引脚 | 备注 |
| --- | --- | --- |
| ADC | PA0、PA1 | 排针引出 |
| DAC | PA4、PA5 | 排针引出 |
| SPI | PB3（SCK）、PB4（MISO）、PB5（MOSI） | 需关闭 JTAG |
| I2C | PB6（SCL）、PB7（SDA） | 上拉按模式选焊 |
| USART1 | PA9（TX）、PA10（RX） | 与 I2C 共用排针 |
| SWD | PA13（SWDIO）、PA14（SWCLK） | 标准 4 线调试口 |
| LED | PD6、PD7、PE13 | 低电平点亮，1k 限流 |
| 按键 | PC13、PC14、PC15 | 100nF 消抖，按下为低 |
| USB | Type-C | 供电 + CH340C 转串口 |

## 跳线与选焊

| 位号 | 作用 | 默认 |
| --- | --- | --- |
| BOOT0 排针 | 选择启动模式 | 短接 0（Flash 启动） |
| I2C 上拉 | I2C 模式时焊接 | 不焊（串口模式） |
| VBAT 电池座 | RTC 后备供电 | 可选 |
