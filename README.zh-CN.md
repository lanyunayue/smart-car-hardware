# 智能车主控板 · 硬件方案笔记

[English](README.md) | [简体中文](README.zh-CN.md)

> **项目性质：硬件方案笔记（非可制造设计）**
>
> - 本仓库只保存方案层面的记录：系统框图、引脚规划、BOM 草案、布局检查清单和网络级连接说明。
> - **不包含**可直接投板的原理图、PCB、Gerber 或 Altium / 立创EDA 工程文件；没有做过 ERC / DRC，也没有打样验证记录。
> - 参考主控是 **STM32F103C8T6**，仅作为引脚规划示例，和软件仓 [`stm32h7-smartcar`](https://github.com/lanyunayue/stm32h7-smartcar) 使用的 STM32H743VIT6 **不是同一版硬件**。
> - 文中器件型号、阻容值和引脚分配只用于方案讨论，真正画图前请按芯片数据手册、模块手册和实物重新核对。

## 仓库内容

| 文件 | 内容 |
|---|---|
| 本 README | 范围说明、系统框图、引脚规划摘要与修正记录 |
| [`docs/schematic_notes.md`](docs/schematic_notes.md) | 网络级连接说明：电源树、MCU 最小系统、电机驱动、传感器与接口 |
| [`docs/BOM.md`](docs/BOM.md) | 选型思路与 BOM 草案 |
| [`docs/pcb_layout.md`](docs/pcb_layout.md) | 布局检查清单（电源、地、晶振、电机电流、去耦） |

## 参考系统框图

```text
7.4V 电池 -> PTC 保险丝 + 防反接 -> 5V DC-DC（MP2307）-> 3.3V LDO（AMS1117-3.3）
                                                    |
                                         STM32F103C8T6（方案参考）
                                                    |
          +-----------------------------------------+-----------------------------------------+
          |                                         |                                         |
   TB6612FNG ×2 电机驱动                 I2C2：MPU6050 + OLED              USART1：HC-05、5 路红外、2 路编码器、按键/LED
```

## 引脚规划（修正版草案，STM32F103C8T6 / LQFP48）

| 功能 | 引脚 | 备注 |
|---|---|---|
| 左右电机 PWM | PA0 / PA1（TIM2_CH1 / CH2） | 到 TB6612FNG PWMA/PWMB |
| 电机方向 | PA2/PA3（左）、PA4/PA5（右） | AIN1/AIN2、BIN1/BIN2 |
| 左编码器 | PA6 / PA7（TIM3_CH1 / CH2） | 正交输入 |
| 右编码器 | PB6 / PB7（TIM4_CH1 / CH2） | 正交输入 |
| I2C2：MPU6050 + OLED | PB10 = SCL，PB11 = SDA | 外接 4.7kΩ 上拉到 3.3V |
| 蓝牙串口 USART1 | PA9 = TX，PA10 = RX | 与 HC-05 交叉连接 |
| 5 路红外循迹 | PB0、PB1、PB8、PB9、PA8 | 从左到右；按模块极性调整 |
| 按键 KEY1 / KEY2 | PB12 / PB13 | 10kΩ 上拉，按下接地 |
| LED2 / LED3 | PC13 / PB14 | 串限流电阻；PC13 驱动能力较弱 |
| SWD 调试 | PA13 = SWDIO，PA14 = SWCLK | 另加 NRST、GND、3.3V |
| 启动配置 | BOOT0 = 44 脚，BOOT1 = PB2 / 20 脚 | 均经 10kΩ 下拉到 GND |
| 主晶振 / 复位 | PD0 / PD1（5 / 6 脚），NRST 7 脚 | 8MHz 晶振 + 负载电容；NRST 阻容复位 |

## 相对旧版修正的点

- **I2C 与右编码器冲突：** 右编码器保留在 PB6/PB7（TIM4），I2C 改到 **I2C2（PB10/PB11）**。
- **红外输入重分配：** 改为 PB0、PB1、PB8、PB9、PA8，避开 JTAG 复用脚 PA15 和原 I2C 引脚。
- **STM32F103C8T6 电源脚修正：** VDD_1/2/3 = 24/36/48，VSS_1/2/3 = 23/35/47，VDDA = 9，VSSA = 8，VBAT = 1。
- **BOOT1 是 PB2（20 脚）**，不是 28 脚；NRST 是 7 脚。
- **TB6612 的 STBY** 通过 10kΩ 上拉到 3.3V，不再占用 PB12。
- **5V DC-DC 反馈电阻：** 按 MP2307 的 0.925V 基准，5V 取上分压 44.2kΩ、下分压 10kΩ（约 5.01V）；旧版 100kΩ/10kΩ 不正确。

## 这份笔记不是什么

- 不是已经完成并验证的硬件项目，不能按仓库内容直接投板或焊接。
- 不是 `stm32h7-smartcar` 的配套 H743 主控板。
- 旧版里的 `hardware/schematic.pdf` 只是纯文本占位文件而非原理图，已删除，由 Markdown 方案笔记替代。

## 如果真要做成板子

1. 在立创EDA 或 Altium 里按 [`docs/schematic_notes.md`](docs/schematic_notes.md) 重画原理图，并逐脚对照 STM32F103C8T6 数据手册。
2. 运行 ERC，修正未连接、电源冲突和重复网络名。
3. 再做 PCB 布局布线和 DRC，打样前核对电源极性、电机电流路径和地回路。
4. 第一次上电先不接电机，用限流电源确认 5V / 3.3V 正常。

## 许可证

MIT，见 [`LICENSE`](LICENSE)。
