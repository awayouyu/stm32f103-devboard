# STM32F103 电赛开发板 非原创（by BilibiliExpert）

![status](https://img.shields.io/badge/status-v1.0%20%E5%8E%9F%E7%90%86%E5%9B%BE%E5%AE%8C%E6%88%90%20%C2%B7%20PCB%20%E5%B8%83%E5%B1%80%E4%B8%AD-orange)
![eda](https://img.shields.io/badge/EDA-%E7%AB%8B%E5%88%9BEDA%20Pro-1a7f37)

一块面向电子设计竞赛与课程实验的 **STM32F103VCT6** 通用开发板：双路电源输入、CH340C 一键下载、常用外设接口全部引出，3 页 A4 原理图，四角 M3 安装孔。

> **状态**：v1.0 原理图已完成（2026-11），PCB 布局进行中，**尚未布线、未打样、未上电验证**。
> 本仓库先公开设计与设计说明，后续每次推进都会更新这里。

![MCU 页原理图](docs/images/sch-01-mcu.png)

## 为什么做这块板

市售最小系统板通常只有排针和一颗 LDO：没有 12V 输入、没有一键下载、ADC 参考电压跟着 3.3V 走、按键没有硬件消抖。电赛现场更需要一块「插上就能用」的板子，于是按自己的使用习惯重新做了一版：

- **双路供电**：Type-C 5V 与 DC 12V / 接线端子都能供电，现场不用到处找电源；
- **一键下载**：CH340C + RTS/DTR 自动控制 BOOT0 与复位，不用手动按 BOOT 键；
- **2.5V 基准**：TL431 给 VREF+ 提供独立基准，ADC 读数不随 3.3V 波动；
- **接口齐全**：ADC / DAC / SPI / I2C / 串口 / SWD 全部用 2.54 排针引出，丝印标注功能。

## 板级结构

```mermaid
flowchart LR
  subgraph 电源
    DC[DC 12V / 接线端子] --> BUCK[Buck 降压]
    USB[Type-C 5V] --> OR[电源合路]
    BUCK -->|+5V| OR
    OR --> LDO[LDO]
    OR --> P5[+5V 排针]
    LDO -->|+3.3V| VREF[TL431 2.5V 基准]
  end

  subgraph 主控
    MCU[STM32F103VCT6<br/>8MHz + 32.768kHz]
  end

  subgraph 接口
    ADC[ADC: PA0 / PA1]
    DAC[DAC: PA4 / PA5]
    SPI[SPI: PB3 / PB4 / PB5]
    I2C[I2C: PB6 / PB7]
    UART[USART1: PA9 / PA10]
    SWD[SWD: PA13 / PA14]
    UI[LED: PD6 / PD7 / PE13<br/>KEY: PC13 / PC14 / PC15]
  end

  LDO --> MCU
  VREF --> MCU
  MCU --- ADC
  MCU --- DAC
  MCU --- SPI
  MCU --- I2C
  MCU --- UART
  MCU --- SWD
  MCU --- UI
  USB -.CH340C USB-UART.-> MCU
```

## 原理图

三页 A4，按「主控 / 电源 / 接口」拆分：

| 页 | 内容 | 图 |
| --- | --- | --- |
| 1 | 单片机电路：最小系统、晶振、复位、BOOT 选择、后备电池、VREF | [sch-01-mcu](docs/images/sch-01-mcu.png) |
| 2 | 电源：Type-C 输入、DCDC、LDO、电源合路、模数地隔离 | [sch-02-power](docs/images/sch-02-power.png) |
| 3 | 接口：USB、串口自动下载、ADC/DAC、SPI、I2C、串口、LED、按键、SWD | [sch-03-interface](docs/images/sch-03-interface.png) |

PCB 布局（进行中，尚未布线）：

![PCB 布局](docs/images/pcb-placement.png)

## 关键设计

- **双输入电源合路**：两路 5V 同时插入时不会互相反灌，现场换电源不用断电；
- **一键下载**：RTS / DTR 经三极管分别拉低 BOOT0 与 NRST，兼容 FlyMcu / mcuisp 的 DTR-RTS 时序；
- **独立基准**：TL431 输出 2.5V 接 VREF+，ADC 满量程按 2.5V 计算，3.3V 供电留有余量；
- **硬件消抖**：每个按键并联 100nF，软件里只需做 10ms 级确认；
- **模数地隔离**：数字地与模拟地在电源入口单点连接，布局时避免模拟回流穿过数字区。

更多取舍记录见 [docs/design-notes.md](docs/design-notes.md)。

## 接口与引脚

完整表格见 [docs/pinout.md](docs/pinout.md)。常用几组：

| 功能 | 引脚 | 备注 |
| --- | --- | --- |
| 超声波 / 外部脉冲 | PA0、PA1 | ADC 输入，也可作 TIM 通道 |
| 模拟输出 | PA4、PA5 | DAC |
| SPI | PB3 / PB4 / PB5 | 排针引出 |
| I2C | PB6 / PB7 | 上拉电阻按 I2C 模式选焊 |
| 串口 | PA9 / PA10 | 与 I2C 共用一组排针，丝印注明 |
| 调试 | PA13 / PA14 / NRST | 标准 SWD |

## 当前状态与已知问题

- [x] 需求与器件选型
- [x] 3 页原理图（ERC 待补）
- [ ] PCB 布线、DRC
- [ ] 打样、焊接、上电
- [ ] 测试固件（LED / 按键 / 串口 / ADC）

已知问题：

1. PCB 未完成，仓库中的布局图只是器件摆放；
2. 串口与 I2C 复用同一组排针，插错不会烧板但会读不到数据，量产前应改丝印；
3. TL431 基准的噪声与温漂尚未实测；
4. Type-C 仅用于供电与串口，未规划 USB 设备功能。

## 后续计划

1. 完成布线并出 Gerber，打样 5 片；
2. 上电顺序：5V → 3.3V → 2.5V 基准 → MCU 复位；
3. 写一版自检固件（LED 流水、按键、串口打印、ADC 读基准），把测试结果补进 README；
4. 下一版考虑加电机驱动与电流采样，作为电机控制底板使用。

## 工具与许可

- 设计工具：立创 EDA Pro（专业版）
- 文档与设计文件：MIT License（见 [LICENSE](LICENSE)）
- 原理图 PDF 待布线完成后补充导出
