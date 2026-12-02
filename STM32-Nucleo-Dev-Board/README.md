# STM32 Nucleo Sensor Interfacing & HAL Firmware

Embedded C sensor drivers and peripheral interfacing modules for the **STMicroelectronics STM32 Nucleo** development board using the **STM32Cube HAL** framework.

> **Porting Note:** Subfolders in this directory are currently being ported from the baseline [`ESP32/`](../ESP32) sensor templates to STM32CubeIDE / HAL C projects. Check individual module folders for pin configurations (`.ioc`) and test status.

## Hardware & Toolchain
* **Development Board:** STMicroelectronics STM32 Nucleo-64 (32-bit ARM Cortex-M, 3.3V Logic)
* **On-Board Programmer:** Integrated ST-LINK/V2-1 (SWD + Virtual COM Port UART)
* **IDE & Code Generator:** STM32CubeIDE / STM32CubeMX
* **Firmware Library:** STM32Cube HAL / LL Drivers

## Hardware & Firmware Notes
* **Operating Voltage:** **3.3V logic.** While many STM32 GPIO pins are 5V-tolerant (`FT` in the datasheet), analog-capable pins (`TTa`) are strictly **3.3V max**—verify pin tolerance in the datasheet before connecting 5V peripherals.
* **I2C Pull-Ups:** External $4.7\text{ k}\Omega$ pull-up resistors to `3V3` are required on `SDA` and `SCL` unless integrated onto the sensor breakout board.
* **Serial Debugging:** Uses the ST-LINK Virtual COM Port (`USART2` on most Nucleo-64 boards) via `HAL_UART_Transmit()` or `printf()` retargeting.
