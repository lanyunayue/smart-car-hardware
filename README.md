# Smart Car Controller Board — Hardware Design Notes

[English](README.md) | [简体中文](README.zh-CN.md)

> **Project type: hardware design notes — not a manufacturable design.**
>
> - This repository contains **scheme-level notes only**: system block diagram, pin plan, BOM draft, layout checklist and net-level connection notes.
> - It does **not** contain a schematic, PCB layout, Gerber files or an Altium / JLCEDA project. No ERC/DRC has been run and no board has been fabricated or tested.
> - The reference MCU is **STM32F103C8T6**, used as a pin-planning example. It is **not the same board** as the STM32H743VIT6 firmware repository [`stm32h7-smartcar`](https://github.com/lanyunayue/stm32h7-smartcar).
> - Component values and pin assignments are for design discussion only; verify them against datasheets and real modules before drawing a schematic.

## What is in this repository

| Document | Content |
|---|---|
| This README | Scope, system block diagram, pin-plan summary and review notes |
| [`docs/schematic_notes.md`](docs/schematic_notes.md) | Net-level connection notes: power tree, MCU minimum system, motor driver, sensors, interfaces |
| [`docs/BOM.md`](docs/BOM.md) | Selection rationale and draft bill of materials |
| [`docs/pcb_layout.md`](docs/pcb_layout.md) | Layout review checklist (power, ground, crystal, motor current, decoupling) |

## Reference system block

```text
7.4 V battery -> PTC fuse + reverse-polarity protection -> 5 V buck (MP2307) -> 3.3 V LDO (AMS1117-3.3)
                                                                     |
                                                        STM32F103C8T6 (reference)
                                                                     |
                 +---------------------------------------------------+---------------------------------------------------+
                 |                                   |                                       |
        TB6612FNG x2 (motor drivers)      I2C2: MPU6050 + OLED              USART1: HC-05, 5-ch IR, 2 encoders, keys/LEDs
```

## Pin plan (corrected draft, STM32F103C8T6 / LQFP48)

| Function | Pin(s) | Notes |
|---|---|---|
| Left / right motor PWM | PA0 / PA1 (TIM2_CH1 / CH2) | To TB6612FNG PWMA/PWMB |
| Motor direction | PA2/PA3 (left), PA4/PA5 (right) | AIN1/AIN2, BIN1/BIN2 |
| Left encoder | PA6 / PA7 (TIM3_CH1 / CH2) | Quadrature input |
| Right encoder | PB6 / PB7 (TIM4_CH1 / CH2) | Quadrature input |
| I2C2: MPU6050 + OLED | PB10 = SCL, PB11 = SDA | External 4.7 kΩ pull-ups to 3.3 V |
| Bluetooth UART (USART1) | PA9 = TX, PA10 = RX | Cross-connect TX/RX to HC-05 |
| 5-channel IR line sensor | PB0, PB1, PB8, PB9, PA8 | Left to right; adjust polarity per module |
| Keys KEY1 / KEY2 | PB12 / PB13 | 10 kΩ pull-up, active-low |
| LEDs LED2 / LED3 | PC13 / PB14 | Series resistor; PC13 has limited drive strength |
| SWD debug | PA13 = SWDIO, PA14 = SWCLK | Plus NRST, GND and 3.3 V |
| Boot configuration | BOOT0 = pin 44, BOOT1 = PB2 / pin 20 | 10 kΩ pull-down to GND |
| Main crystal / reset | PD0 / PD1 (pins 5/6), NRST pin 7 | 8 MHz crystal + load caps; NRST RC reset |

## Issues corrected relative to the earlier draft

- **I2C pin conflict:** PB6/PB7 are kept for the right encoder (TIM4); I2C moved to **I2C2 on PB10/PB11**.
- **IR inputs reallocated** to PB0, PB1, PB8, PB9 and PA8 to avoid the JTAG pin PA15 and the former I2C pins.
- **STM32F103C8T6 supply pins corrected:** VDD_1/2/3 = 24/36/48, VSS_1/2/3 = 23/35/47, VDDA = 9, VSSA = 8, VBAT = 1.
- **BOOT1 is PB2 (pin 20)**, not pin 28; NRST is pin 7.
- **TB6612 STBY** is tied to 3.3 V through 10 kΩ instead of using PB12.
- **5 V buck feedback:** with the MP2307 0.925 V reference, 44.2 kΩ top / 10 kΩ bottom gives about 5.01 V; the earlier 100 kΩ/10 kΩ values were incorrect.

## What this repository is not

- Not a verified hardware project and not ready to fab, solder or order from this repo alone.
- Not the companion H743 controller board for the firmware repository.
- The old `hardware/schematic.pdf` was a text-only placeholder rather than a schematic and has been removed; the Markdown notes replace it.

## If you want to turn it into a real board

1. Redraw the schematic in JLCEDA or Altium from [`docs/schematic_notes.md`](docs/schematic_notes.md), checking each MCU pin against the STM32F103C8T6 datasheet.
2. Run ERC and resolve unconnected pins, power-net conflicts and duplicated net names.
3. Draw the PCB, run DRC and review power polarity, motor-current paths and ground returns before fabrication.
4. On first power-up, leave motors disconnected and use a current-limited supply to verify 5 V and 3.3 V rails.

## License

MIT — see [`LICENSE`](LICENSE).
