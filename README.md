# gps-a2200-a-breakout-board

Breakout board for the GPS A2200-A module, exposing all pins with convenient connector layout.

![PCB](pcb.png)

## Overview

This breakout board provides a standard 60-pin header connection to the compact GPS A2200-A receiver (7×14mm), making it easy to use in DIY projects without soldering direct to the module.

### Features

- **Full pinout**: All 39 pins exposed through 60-pin connector
- **Power distribution**: +5V, GND, and logic-level inputs
- **Data interface**: UART/RS234 output for GPS positioning data
- **Compact design**: Matches standard Raspberry Pi headers
- **Easy to build**: Surface mount friendly

## Technical Details

| Specification | Value |
|---------------|-------|
| Module | A2200-A (7×14mm) |
| Interface | UART/RS234 protocol |
| Power | +5V DC input via GPIO pins 21 and 18 |
| Connector | 60-pin female header, 2.54mm pitch |

## License

Released under the Creative Commons Attribution 4.0 License: https://creativecommons.org/licenses/by/4.0/
