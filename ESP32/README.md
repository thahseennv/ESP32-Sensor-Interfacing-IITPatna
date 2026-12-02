# ESP32 Sensor Interfacing & IoT Modules

Reference firmware implementations for sensor interfacing, serial communication, and wireless telemetry on the **ESP32 (ESP-WROOM-32)** development board.

## Hardware & Toolchain
* **Microcontroller:** Espressif ESP32 (Dual-Core 32-bit LX6, 3.3V Logic)
* **Development Environment:** Arduino IDE / PlatformIO / VS Code
* **Communication Interfaces:** UART, I2C, SPI, Wi-Fi / BLE

## Hardware Notes
* **Operating Voltage:** **3.3V logic only.** Ensure 5V sensors use a bidirectional logic-level shifter or voltage divider on RX/input pins.
* **ADC Considerations:** `ADC2` pins cannot be used simultaneously with Wi-Fi; prefer `ADC1` pins (`GPIO32`–`GPIO39`) for analog sensors when wireless telemetry is active.
* **Strapping Pins:** Avoid pulling `GPIO0`, `GPIO2`, `GPIO12`, or `GPIO15` to conflicting states during boot.

## Folder Contents
Each subfolder contains standalone firmware for a specific sensor or peripheral module along with wiring notes and serial monitor output formats.
