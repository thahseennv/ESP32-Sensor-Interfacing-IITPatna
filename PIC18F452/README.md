# PIC18F452 Embedded C & PICkit 3 Interfacing

Register-level and peripheral driver firmware for the **Microchip PIC18F452** microcontroller, programmed and debugged via the **PICkit 3** In-Circuit Serial Programmer (ICSP).

> **Porting Note:** Subfolders in this directory are currently being ported from the baseline [`ESP32/`](../ESP32) sensor templates to bare-metal Embedded C (XC8). Check individual module headers for hardware verification status.

## Hardware & Toolchain
* **Microcontroller:** Microchip PIC18F452 (40-Pin DIP, 8-bit Architecture, 5V Logic)
* **Programmer / Debugger:** Microchip PICkit 3 (ICSP)
* **IDE & Compiler:** MPLAB X IDE + Microchip XC8 Compiler
* **Simulation (Optional):** Proteus Design Suite

## PICkit 3 ICSP Pinout Mapping

| PICkit 3 Pin | Signal | PIC18F452 Pin | Hardware Requirement |
| :--- | :--- | :--- | :--- |
| **Pin 1** | $\overline{\text{MCLR}}$ / $V_{PP}$ | Pin 1 ($\overline{\text{MCLR}}$) | $10\text{ k}\Omega$ pull-up resistor to $+5\text{V}$ ($V_{DD}$) |
| **Pin 2** | $V_{DD}$ Target | Pin 11, Pin 32 | $+5\text{V}$ regulated supply |
| **Pin 3** | $V_{SS}$ (GND) | Pin 12, Pin 31 | Common ground |
| **Pin 4** | PGD (ICSPDAT) | Pin 40 (`RB7`) | Dedicated to programming during flashing |
| **Pin 5** | PGC (ICSPCLK) | Pin 39 (`RB6`) | Dedicated to programming during flashing |
| **Pin 6** | PGM (LVP) | Pin 38 (`RB5`) | Leave unconnected (`#pragma config LVP = OFF`) |

## Hardware & Firmware Notes
* **Operating Voltage:** **5V TTL/CMOS logic.** When interfacing 3.3V-only I2C/SPI sensors (ported from ESP32), use a logic-level converter on `SDA`/`SCL` or `MOSI`/`SCK`.
* **Configuration Bits:** Always configure oscillator mode (`HS` / `XT`), disable Watchdog Timer (`WDT = OFF`) during initial testing, and disable Low-Voltage Programming (`LVP = OFF`).
* **Analog Pins:** `PORTA` (`RA0`–`RA5`) and `PORTE` default to analog mode on reset—configure `ADCON1` properly before using them as digital I/O.
