# Digital Gauge Cluster - Phase 1 Firmware

## Overview
This is the production firmware for an ESP32-based Digital Gauge Cluster reading data from a SparkFun STN1110 (ELM327 compatible) OBD-II UART module. The system polls vehicle data (RPM, Speed, Coolant Temp, Voltage) and displays it on a TFT screen.

## Hardware Requirements
- **MCU**: ESP32-WROOM-32 (DevKit V1 or similar)
- **OBD Interface**: SparkFun STN1110 / ELM327 UART Adapter
- **Display**: TFT Display compatible with `TFT_eSPI` (e.g., ILI9341, ST7789)
- **Connection**: UART2

## Wiring Diagram

| ESP32 Pin | STN1110 Pin | Function |
|-----------|-------------|----------|
| GPIO 16   | TX          | UART RX  |
| GPIO 17   | RX          | UART TX  |
| GND       | GND         | Ground   |
| 3V3/5V    | VCC         | Power    |

*Note: Ensure common ground between ESP32 and STN1110.*

## Software Configuration

### 1. PlatformIO Setup
The project uses PlatformIO. Open the folder in VS Code.

### 2. Display Configuration
This firmware uses the `TFT_eSPI` library. You **MUST** configure the driver for your specific display hardware.
1. Go to `.pio/libdeps/esp32dev/TFT_eSPI/User_Setup.h` (or create a project-local `User_Setup.h`).
2. Select your driver (e.g., `#define ILI9341_DRIVER`).
3. Define your pins (TFT_CS, TFT_DC, TFT_RST, SPI PINS).

### 3. Debugging
- By default, debug prints are enabled in `src/OBD2.cpp`.
- To disable for production, change `#define DEBUG 1` to `#define DEBUG 0` in `src/OBD2.cpp`.

## Usage
1. Flash the firmware to the ESP32.
2. Connect the system to the vehicle's OBD-II port.
3. Turn the key to ON/ACC.
4. The screen will initialize and show gauges.
5. Once the STN1110 connects (indicated by debug log "Initialization complete"), values will update in real-time.

## Parsing Rules (Verified)
- **RPM**: `((A * 256) + B) / 4`
- **Speed**: `A` (KPH) converted to MPH.
- **Coolant (GM)**: `((A * 256) + B) / 10 - 40` (Celsius).
- **Voltage**: `((A * 256) + B) / 1000`.

## Architecture
- **Non-Blocking**: Uses a state machine in `OBD2.cpp`.
- **UI**: `Display.cpp` handles rendering, updating only changed values to prevent flickering.
