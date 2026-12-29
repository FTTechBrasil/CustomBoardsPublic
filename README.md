# TMX Tech Boards for Arduino

![Arduino IDE Support](https://img.shields.io/badge/Arduino-IDE%20Support-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-SAMD51%20(Cortex--M4F)-orange?style=for-the-badge)
![Version](https://img.shields.io/badge/Release-v3.0.3-blue?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

Official Arduino board packages for the **TMX Tech** (formerly FT Tech) SmartNode boards. The packages keep the name `FTTech` in the Arduino IDE.

Full pinouts and tutorials: [TMX Tech Wiki](https://github.com/TMXTechHQ/Documentation/wiki/SmartNode-Boards-and-Variants).

---

## 🚀 Supported Boards

| Board | Microcontroller | Package | Hardware Version (menu) | Variant |
| :--- | :--- | :--- | :--- | :--- |
| SmartNode 3S, V9 or newer | ATSAMD51J20A | FTTech SAMD Boards | `V9 or Newer` | `smartnode_3s` |
| SmartNode 3S, V8 or older | ATSAMD51J20A | FTTech SAMD Boards | `V8 or Older` | `smartnode_3s_old` |
| SmartNode 1S V1 | ATSAMD51G18A | FTTech SAMD Boards | `V1` | `smartnode_1s` |
| SmartNode 1S V0 | ATSAMD51G18A | FTTech SAMD Boards | `V0` | `smartnode_1s_old` |
| SmartNode Swarm | ATSAMD51G18A | FTTech SAMD Boards | `Swarm` (board SmartNode 1S) | `smartnode_swarm` |
| SmartNode 1S S3 | ESP32-S3 (N8R2) | FTTech ESP32 Boards | – | `smartnode_1s_s3` |

❗ Pin numbers change between versions. Check the version of your board and select it in **Tools > Hardware Version** before uploading.

---

## ✨ Release Highlights

**FTTech SAMD Boards 3.0.3**

*   **SmartNode 3S (V8 and V9):** sketches can use all the memory of the ATSAMD51J20A: 1 MB of flash and 256 KB of RAM (was 512 KB and 192 KB).
*   Tested on a SmartNode 3S V8: 883 KB sketch, 205 KB of RAM, and `Serial3` RX/TX from 300 to 921600 bps. The other boards were only compiled.

**FTTech ESP32 Boards 1.0.3**

*   **SmartNode 1S S3:** `Serial1`, `RX1`, and `TX1` use GPIO 38/39 by default, and the macro `ESP32` is defined.

**FTTech SAMD Boards 3.0.2** (no pin number changed)

*   **SmartNode 3S:** fixed `Serial3` (Click 3), PWM on PA12, PA13, PA20, PA22, and PA23, and the missing interrupts of I2C slave mode.
*   **SmartNode 1S:** fixed `analogRead(A0)` (V1 and V0) and `attachInterrupt()` on D11.
*   **All boards:** `analogWrite()` no longer accesses invalid memory on A5 (3S) and SDA/SCL (1S, Swarm).

---

## 📍 Pin Assignment Reference (SmartNode 3S)

### SmartNode 3S V8 (Old)
| Function | Arduino Pin | Port | Notes |
| :--- | :--- | :--- | :--- |
| **Serial1 RX/TX** | D13 / D11 | PA17 / PA16 | Click 1 |
| **Serial2 RX/TX** | D0 / D1 | PA13 / PA12 | Click 2 |
| **Serial3 RX/TX** | D41 / D42 | PB30 / PB31 | Click 3 (needs 3.0.2 or newer) |
| **Serial4 RX/TX** | D9 / D16(A3) | PA07 / PA04 | Click 4 |
| **I2C SDA / SCL** | D23 / D24 | PA22 / PA23 | Main Bus |
| **SPI MISO/MOSI/SCK** | D25/D26/D27 | PB11/PB12/PB13 | Main Bus |
| **CLICK_ONE PWR** | D43 | PA21 | Power Control |
| **CLICK_TWO PWR** | D49 | PB16 | Power Control |
| **CLICK_THREE PWR**| D50 | PB17 | Power Control |
| **CLICK_FOUR PWR** | D52 | PB22 | Power Control |
| **POWER_5V** | D45 | PB07 | 5 V rail |

### SmartNode 3S V9 (New)
| Function | Arduino Pin | Port | Notes |
| :--- | :--- | :--- | :--- |
| **Serial1 RX/TX** | D13 / D7 | PA17 / PA16 | Click 1 |
| **Serial2 RX/TX** | D0 / D1 | PA13 / PA12 | Click 2 |
| **Serial3 RX/TX** | D9 / D10 | PB30 / PB31 | Click 3 (needs 3.0.2 or newer) |
| **Serial4 RX/TX** | D5 / D26(A3) | PA07 / PA04 | Click 4 |
| **I2C SDA / SCL** | D37 / D38 | PA22 / PA23 | Main Bus |
| **SPI MISO/MOSI/SCK** | D39/D40/D41 | PB11/PB12/PB13 | Main Bus |
| **CLICK_ONE PWR** | D11 | PA21 | Power Control |
| **CLICK_TWO PWR** | D18 | PB16 | Power Control |
| **CLICK_THREE PWR**| D19 | PB17 | Power Control |
| **CLICK_FOUR PWR** | D21 | PB22 | Power Control |
| **POWER_5V** | D14 | PB07 | 5 V rail |
| **WUSB Pin** | D48 | PA27 | Special Function |

---

## ⚠️ Known Issues

**FTTech SAMD Boards 3.0.1** (fixed in 3.0.2)

*   **SmartNode 3S, all versions:** `Serial3` (Click 3) does not receive data (RX).
*   **SmartNode 1S V1 and V0:** `analogRead(A0)` reads the wrong pin (PB03 instead of PA02).
*   **SmartNode 1S and Swarm:** `attachInterrupt()` does not work on D11 (PA27, `PIN_RTC` on V1).

**FTTech ESP32 Boards 1.0.1** (fixed in 1.0.3)

*   **SmartNode 1S S3:** `Serial1.begin(baud)` without pins, and the names `RX1`/`TX1`, use GPIO 15/16. Always pass the pins: `Serial1.begin(9600, SERIAL_8N1, PIN_SERIAL1_RX, PIN_SERIAL1_TX)`.
*   **SmartNode 1S S3:** the macro `ESP32` is not defined. Libraries that test `#ifdef ESP32` may not recognize the board; `ARDUINO_ARCH_ESP32` is defined.

---

## 🛠️ Installation

1.  Add the following URL to your **Additional Boards Manager URLs**:
    ```text
    https://raw.githubusercontent.com/TMXTechHQ/CustomBoardsPublic/master/IndexFiles/package_fttech_index.json
    ```
2.  Search for **FTTech** in the Boards Manager and install the package for your board.
3.  For **FTTech ESP32 Boards**, also install the `esp32` package by Espressif in the version shown in the package name (`3.3.5` for version 1.0.3).

---

## 📄 License

MIT License. Copyright © 2026 **FTTech - Soluções em Tecnologia**.
