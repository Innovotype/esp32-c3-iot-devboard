# ESP32-C3 IoT Development Board

A 4-layer IoT development board built around the ESP32-C3 Wi-Fi/BLE module, with Li-Po charging, on-board sensing, storage and a full USB-C power and data path.

![ESP32-C3 IoT development board, top view](docs/images/board-top.jpg)

## Overview

IoT prototypes usually need wireless connectivity, a few sensors, somewhere to log data and the option to run from a battery. This board puts all of that on one 80 × 54 mm PCB, so a prototype can go from bench to battery-powered field test without extra modules or wiring.

The design is split into four schematic sheets: power, MCU and USB, sensors, and user interface.

## Key specifications

| | |
|---|---|
| Board | 80 × 54 mm, 4 layers (signal / power / power / signal), 1.6 mm |
| Microcontroller | ESP32-C3-WROOM-02-H4 module: RISC-V, Wi-Fi 2.4 GHz, Bluetooth LE 5 |
| USB | USB-C receptacle, CP2102N USB-UART bridge with auto-reset/boot circuit |
| USB protection | USBLC6-2SC6 ESD clamp on D+/D−, 1.1 A PPTC resettable fuse |
| Battery | Single-cell Li-Po via 2-pin JST PH connector |
| Charger | Microchip MCP73871 with load-sharing power path, charging / charged / power-good LEDs |
| Regulator | LM1117-3.3, 3.3 V / 800 mA LDO |
| Storage | W25Q32JV 32 Mbit SPI NOR flash, microSD card slot |
| Sensors | BME280 temperature / humidity / pressure (I²C), TEMT6000 ambient light, electret microphone with MAX4466 amplifier |
| User interface | Reset and boot buttons, I²C OLED display connector, breakout header for remaining GPIO, test points |
| Parts | 89 footprints |
| EDA tool | KiCad 10 |

## Design notes

- **Power path.** USB-C 5 V feeds the MCP73871 Li-Po charger, whose load-sharing power path lets the board run from USB while charging and fall back to the battery when unplugged. An LM1117 LDO provides the 3.3 V rail.
- **Stack-up.** The two inner layers are dedicated plane layers, giving solid reference planes under the signal layers.
- **Net classes.** Dedicated classes for 3.3 V, 5 V/VBUS, ground, USB data, SPI, I²C, control and sensor nets set track widths and clearances per function.
- **Programming.** The CP2102N's RTS/DTR lines drive two BC817 transistors for automatic reset and boot-mode entry, so firmware flashes over USB with no button presses.

## Repository contents

```
hardware/kicad/
  ESP32_Microcontroller_PCB.kicad_pro   KiCad project (open this)
  ESP32_Microcontroller_PCB.kicad_sch   Top sheet: power
  ESP32-C3-02.kicad_sch                 MCU, USB, flash, microSD
  Sensors.kicad_sch                     BME280, light sensor, microphone
  User_Interface.kicad_sch              Buttons, OLED connector, breakout
  ESP32_Microcontroller_PCB.kicad_pcb   4-layer PCB layout
  fp-lib-table, sym-lib-table           Project library tables
docs/images/                            Board images
```

## Opening the project

Open `hardware/kicad/ESP32_Microcontroller_PCB.kicad_pro` in KiCad 10 or later. Symbols and footprints are stored inside the schematic and PCB files, so the design opens and views correctly on its own.

## License

Hardware design files are released under the [CERN Open Hardware Licence v2 – Permissive](LICENSE) (CERN-OHL-P-2.0).

---

Designed by **Mohamed Osman** · [Innovotype](https://innovotype.com) · Innovation made into prototypes
