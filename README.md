# Embedded Systems & IoT Internship — IIT Patna (Summer 2026)

Firmware implementations, peripheral drivers, and multi-platform sensor interfacing projects developed during my **Embedded Systems & IoT Internship** at **Incubation Centre, IIT Patna** (June – July 2026).

## Repository Architecture

This repository organizes sensor interfacing and embedded firmware across three microcontroller architectures—covering 8-bit PIC, 32-bit ARM Cortex-M, and dual-core Xtensa/RISC-V IoT platforms:

| Directory | Target Hardware | Core Architecture | Toolchain / Framework | Status |
| :--- | :--- | :--- | :--- | :--- |
| [`ESP32/`](./ESP32) | Espressif ESP32 / WROOM | 32-bit Xtensa LX6 | Arduino Framework / ESP-IDF | Verified |
| [`PIC18F452/`](./PIC18F452) | Microchip PIC18F452 | 8-bit PIC18 | MPLAB X IDE / XC8 + PICkit 3 | In Progress (Porting) |
| [`STM32-Nucleo-Dev-Board/`](./STM32-Nucleo-Dev-Board) | STMicroelectronics STM32 Nucleo | 32-bit ARM Cortex-M | STM32CubeIDE / STM32 HAL | In Progress (Porting) |

## Key Technical Focus Areas
* **Sensor Interfacing & Data Acquisition:** Analog/digital environmental, motion, and proximity sensors using ADC, GPIO, and interrupt-driven polling.
* **Serial Communication Protocols:** Hardware and bit-banged implementations of **UART**, **I2C**, and **SPI**.
* **Cross-Platform Firmware Porting:** Adapting sensor driver logic across 3.3V (ESP32, STM32) and 5V (PIC18F452) hardware ecosystems.
* **IoT Telemetry & Edge Integration:** Real-time sensor readout, serial debugging, and edge-to-cloud data formatting.

## Author
* **Thahseen NV** — B.Tech ECE (Embedded Systems), Lovely Professional University  
  GitHub: [@thahseennv](https://github.com/thahseennv)
