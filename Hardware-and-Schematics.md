# 🔌 Hardware & Schematics Guide

ESP32-R3X is fully hardware-compatible with the official **[CiferTech ESP32-DIV](https://github.com/cifertech/ESP32-DIV/wiki/Schematics)** schematic layout on the ESP32-S3 microcontroller platform.

---

## 📋 Comprehensive Pin Allocation

### 1. ILI9341 TFT Display
Connected via the dedicated high-speed HSPI3 peripheral:
| Signal | ESP32-S3 GPIO | Description / Notes |
| :--- | :--- | :--- |
| **SCK / CLK** | **GPIO 36** | High-Speed SPI Clock (40MHz) |
| **MOSI / SDI / DIN** | **GPIO 35** | SPI Master Out / Slave In |
| **MISO / SDO** | **GPIO 37** | SPI Master In / Slave Out |
| **CS** | **GPIO 17** | Active LOW Chip Select |
| **DC / RS** | **GPIO 16** | Command / Data Select |
| **RESET** | **EN / RESET** | Tied to hardware EN / Reset pin (`-1` in software) |
| **BL / LED** | **GPIO 7** | Backlight Control via SI2302 / 8050 NPN Transistor (LEDC PWM) |

---

### 2. XPT2046 Resistive Touch Controller
Shares the SPI data lines with the display and uses a dedicated chip select:
| Signal | ESP32-S3 GPIO | Description / Notes |
| :--- | :--- | :--- |
| **T_CLK / SCK** | **GPIO 36** | Shared SPI Clock |
| **T_DIN / MOSI** | **GPIO 35** | Shared SPI MOSI |
| **T_DO / MISO** | **GPIO 37** | Shared SPI MISO |
| **T_CS** | **GPIO 18** | Dedicated Touch Chip Select |
| **T_IRQ** | *Unused* | Software polled at 50Hz via `Touchscreen.cpp` |

---

### 3. CC1101 Sub-GHz Transceiver (300 MHz – 928 MHz)
| Signal | ESP32-S3 GPIO | Description / Notes |
| :--- | :--- | :--- |
| **SCK** | **GPIO 12** | Secondary SPI Clock |
| **MISO** | **GPIO 13** | Secondary SPI MISO |
| **MOSI** | **GPIO 11** | Secondary SPI MOSI |
| **CSN / CS** | **GPIO 5** | CC1101 Chip Select (Active LOW) |
| **GDO0 (TX)** | **GPIO 6** | Digital TX modulation signal |
| **GDO2 (RX)** | **GPIO 3** | Digital RX demodulation signal |

---

### 4. NRF24L01+ 2.4 GHz Transceiver (Multi-Module Support)
| Signal | ESP32-S3 GPIO | Description / Notes |
| :--- | :--- | :--- |
| **SCK / MOSI / MISO** | **GPIO 12 / 11 / 13** | Shared Secondary SPI Bus |
| **CE 1 / CSN 1** | **GPIO 15 / GPIO 4** | Primary NRF24 Module (WLAN Jammer / Analyzer) |
| **CE 2 / CSN 2** | **GPIO 47 / GPIO 48**| Secondary Transceiver (Dual-Radio Sweeping) |
| **CE 3 / CSN 3** | **GPIO 14 / GPIO 21**| Scanner / MouseJack Module |

---

### 5. PN532 13.56 MHz RFID / NFC Transceiver
| Signal | ESP32-S3 GPIO | Description / Notes |
| :--- | :--- | :--- |
| **SCK / MOSI / MISO** | **GPIO 12 / 11 / 13** | Shared Secondary SPI Bus |
| **SS / CS** | **GPIO 5** | Active LOW Slave Select |

---

### 6. NEO-6M GPS Module
| Signal | ESP32-S3 GPIO | Description / Notes |
| :--- | :--- | :--- |
| **GPS RX** | **GPIO 5** | ESP32 TX -> GPS RX (Hardware UART2 @ 9600 baud) |
| **GPS TX** | **GPIO 6** | GPS TX -> ESP32 RX (Hardware UART2 @ 9600 baud) |

---

### 7. Infrared (IR) Transceiver
| Signal | ESP32-S3 GPIO | Description / Notes |
| :--- | :--- | :--- |
| **IR Transmitter (TX)**| **GPIO 14** | 38kHz High-Power IR LED (RMT driver) |
| **IR Receiver (RX)** | **GPIO 21** | 38kHz Demodulated Receiver (TSOP4838 / VS1838) |

---

### 8. PCF8574 I2C Push-Button Expander
| Signal | ESP32-S3 GPIO | Description / Notes |
| :--- | :--- | :--- |
| **SDA** | **GPIO 1** | I2C Data (Auto-probed across 0x20 – 0x27 / 0x38 – 0x3F) |
| **SCL** | **GPIO 2** | I2C Clock (400kHz Fast Mode) |
| **P7** | Up Button | Active LOW with internal pull-up |
| **P5** | Down Button | Active LOW with internal pull-up |
| **P3** | Left Button | Active LOW with internal pull-up |
| **P4** | Right Button | Active LOW with internal pull-up |
| **P6** | Select / OK Button | Active LOW with internal pull-up |

---

### 9. MicroSD Storage Bus
| Signal | ESP32-S3 GPIO | Description / Notes |
| :--- | :--- | :--- |
| **CS / CD** | **GPIO 10** | MicroSD SPI Chip Select |
| **SCK** | **GPIO 12** | Shared SPI Clock |
| **MOSI** | **GPIO 11** | Shared SPI Master Out |
| **MISO** | **GPIO 13** | Shared SPI Master In |
| **Card Detect** | **GPIO 38** | Card detect line (pulled low on insertion) |

---

## 🔍 Built-in Hardware Info & Pin Inspection Engine

ESP32-R3X features an advanced on-device **Hardware Info & Probe Engine** (`Tools -> Hardware Info`):

- **12 Monitored Modules**:
  1. `CC1101 SUB-GHZ` (SPI2, CS: 5)
  2. `NRF24 HUB (SLOT1)` (SPI2, CE: 15, CSN: 4)
  3. `NRF24 HUB (SLOT2)` (SPI2, CE: 47, CSN: 48)
  4. `NRF24 HUB (SLOT3)` (SPI2, CE: 14, CSN: 21)
  5. `SD STORAGE BUS` (SPI2, CS: 10)
  6. `PN532 RFID / NFC` (SPI2, SS: 5)
  7. `NEO-6M GPS` (UART2, RX: 5, TX: 6)
  8. `IR TRANSCEIVER` (GPIO, TX: 14, RX: 21)
  9. `PCF8574 I2C EXP` (I2C, SDA: 1, SCL: 2)
  10. `ILI9341 DISPLAY` (HSPI3, CS: 17, DC: 16)
  11. `XPT2046 TOUCH` (HSPI3, CS: 18, CLK: 36)
  12. `WIFI & BLE 5.0` (SoC Internal Radio)

### Eliminating False-Positive Detections:
Older firmware implementations checked only whether bus lines returned `> 0`, which yielded false `OK` readings on disconnected hardware due to floating inputs or internal pull-ups returning `0xFF`. The upgraded detection engine strictly performs:
- **CC1101**: Validates `PARTNUM == 0x00` and `VERSION` range, followed by a bidirectional pattern read/write test (`0x55` and `0xAA` on `PKTLEN`).
- **NRF24**: Verifies chip connection using bidirectional RF channel writing (`0x3C`/`0x5A`) and readback verification.
- **MicroSD**: Validates hardware initialization via `SD.cardType() != CARD_NONE`.
- **PN532**: SPI firmware query via `s_nfc.getFirmwareVersion()`.
- **GPS**: Active stream listening on UART2 for ASCII NMEA sentence headers.
- **IR Receiver**: Pulldown bias validation distinguishing true TSOP receiver pull-up from open/floating lines.
- **I2C Bus**: Active ACK probing across valid address windows `0x08..0x77`.

### Interactive Per-Module Pin Inspection:
From the Hardware Info list, tapping any module or pressing `SELECT` opens the **Pinout & Inspection** screen:
- Complete schematic pin mapping with GPIO numbers, directional indicators, and bus assignments.
- Real-time `STATUS: CONNECTED [ONLINE / OK]` or `STATUS: NOT DETECTED [DISCONNECTED]` badge.
- Interactive **`[TEST NOW]`** button: allows re-probing just that module on-demand to test custom wiring, breakout boards, or breadboard connections without restarting the device.

