# GPS Tracker with STM32

A custom 4-layer GPS/GSM tracker board built around an STM32F030C8 microcontroller and a SIM808 GSM/GPS module, designed in KiCad 10 from schematic to PCB layout.

The board takes a 12 V input, steps it down to a 3.3 V rail with a TPS5430 buck converter, and provides a Mini SIM socket, U.FL antenna connectors for GSM and GPS, status LEDs, push buttons, and breakout headers for programming and for the SIM808 control lines.

---

## Overview

This project covers the hardware design of a compact GPS tracker: schematic capture, component selection, 4-layer PCB layout, and generation of manufacturing files (Gerbers, drill files and placement files).

The schematic was recreated from a reference tutorial video and laid out as my own PCB in KiCad 10 (see [Credits](#credits)).

The board integrates:

- STM32F030C8T6 microcontroller (LQFP-48)
- SIM808 GSM/GPRS + GPS module
- 12 V screw-terminal power input with fuse and P-MOSFET in the input path
- TPS5430 buck converter generating the 3.3 V rail
- Mini SIM card socket with ESD protection on the SIM lines
- Two U.FL connectors (GSM antenna, GPS antenna)
- Status LEDs, user button and reset button
- Two 8-pin headers (GPIO/UART/SPI and SWD/SIM808 control)
- 4 mounting holes
- 4-layer PCB

---

## Features

- STM32F030C8Tx microcontroller
- SIM808 module with GSM and GPS functionality
- Mini SIM socket (with SMF05CT1G ESD protection array)
- U.FL connectors for external GSM and GPS antennas
- 12 V input via 5.08 mm screw terminal
- Fuse and AO3401A P-channel MOSFET in the input path
- TPS5430DDA buck regulator with B340 Schottky diode and 15 µH inductor
- Power LED and two user LEDs
- User push button and reset push button
- SWD programming header pins
- UART and SPI pins broken out on a header
- SIM808 UART, reset and power-key lines broken out on a header
- 4-layer PCB with ground copper on all layers
- Full manufacturing files included

---

## Software Used

- **KiCad 10**

---

## Hardware Architecture

The design is divided into functional blocks, matching the sheet layout of the schematic.

### Power Input

The board is powered through a 2-pin screw terminal (`J1`) with a **+12 V** input. The input path contains a fuse (`F1`) and an AO3401A P-channel MOSFET (`Q1`), followed by a 10 µF input capacitor (`C4`).

### Voltage Regulation

A **TPS5430DDA** step-down converter (`U2`) generates the board's **+3.3 V** rail. The block uses a 15 µH inductor (`L1`), a B340 Schottky diode (`D2`), a feedback divider (`R5`, `R6`, `R7`) and bulk capacitance (`C1`, `C9`). A zener diode (`D1`) is also connected across the 3.3 V rail.

### STM32 Block

An **STM32F030C8Tx** (`U4`) is the main microcontroller, with a crystal (`Y1`) and its load capacitors, decoupling capacitors, a reset button (`SW2`), a user button (`SW1`), and two user LEDs (`D4`, `D5`).

- `PA9` / `PA10` — UART connection to the SIM808
- `PB9` — SIM808 power key
- `PF7` — SIM808 reset
- `PA2` / `PA3` — UART pins broken out on `J2`
- `PA4`–`PA7` — SPI1 / GPIO pins broken out on `J2`
- `PA13` / `PA14` — SWDIO / SWCLK
- `PB12` / `PB13` — LED outputs
- `PB11` — user button input

### SIM808 Block

The **SIM808** module (`U1`) provides GSM/GPRS connectivity and a GPS receiver. It is supplied from the board's 3.3 V rail and connected to the STM32 over UART, with reset and power-key control lines. GSM and GPS antennas connect through two **U.FL** connectors (`GSM1`, `GPS1`).

### SIM Socket

A Mini SIM socket (`J3`, part no. 693010020611) connects to the SIM808's SIM interface. An **SMF05CT1G** ESD protection array (`U3`) is placed on the SIM lines.

### Connector Pins

| Header | Pins |
| ------ | ---- |
| `J2` (left) | GND, PA7 (SPI1 MOSI), PA6 (SPI1 MISO), PA5 (SPI1 CLK), PA4, USART RX, USART TX, +3.3 V |
| `J4` (right) | GND, SWDIO, NRST, SWDCLK, SIM_RESET, SIM_RX, SIM_TX, SIM_PWRKEY |

---

## Schematic

The schematic was drawn in KiCad 10 and organised into blocks for the SIM808, STM32, power input, voltage regulation, SIM socket, antennas, connector pins and mounting-hole pads.

---

## PCB Design

The board uses a **4-layer stackup**, with a ground copper zone on all four layers.

### PCB Stackup

| Physical Layer | KiCad Layer | Description          |
| -------------- | ----------- | -------------------- |
| Layer 1        | F.Cu        | Top copper           |
| Layer 2        | In1.Cu      | Inner copper layer 1 |
| Layer 3        | In2.Cu      | Inner copper layer 2 |
| Layer 4        | B.Cu        | Bottom copper        |

---

## 3D Views

### Front View

![3D Front View](docs/gps_tracker_3dtop.png)

The top side with the screw terminal, buck converter, inductor, STM32, crystal, LEDs, buttons and header pins.

### Back View

![3D Back View](docs/gps_tracker_3dbottom.png)

The bottom side with the SIM808 module, Mini SIM socket, U.FL connectors and the 220 µF tantalum capacitor.

---

## Copper Layer Layout

### Front Copper — F.Cu

![F.Cu](docs/gps_pcb_l1.png)

### Inner Copper Layer 1 — In1.Cu

![In1.Cu](docs/gps_pcb_l2.png)

### Inner Copper Layer 2 — In2.Cu

![In2.Cu](docs/gps_pcb_l3.png)

### Back Copper — B.Cu

![B.Cu](docs/gps_pcb_l4.png)

---

## PCB Specifications

| Parameter       | Value                          |
| --------------- | ------------------------------ |
| PCB Layers      | 4                              |
| Board Size      | ~44 × 60 mm                    |
| PCB Thickness   | 1.6 mm                         |
| Design Tool     | KiCad 10                       |
| Microcontroller | STM32F030C8Tx (LQFP-48)        |
| Cellular / GPS  | SIM808                         |
| Input Voltage   | 12 V                           |
| Regulator       | TPS5430DDA (buck) → +3.3 V rail |
| SIM Socket      | Mini SIM                       |
| Mounting Holes  | 4                              |

---

## Main Components

- STM32F030C8Tx
- SIM808 GSM/GPS module
- TPS5430DDA buck converter
- B340 Schottky diode
- 15 µH power inductor
- AO3401A P-channel MOSFET
- SMF05CT1G ESD protection array
- Mini SIM card socket (693010020611)
- 2 × U.FL connectors
- Crystal (5.0 × 3.2 mm SMD)
- Screw terminal, 2 × 8-pin headers
- LEDs, push buttons, resistors and capacitors

---

## Learning Outcomes

This project provided hands-on experience with:

- Recreating a schematic from a reference design
- Hierarchical-style block organisation in a schematic
- 4-layer PCB layout
- Buck converter layout (inductor, catch diode, feedback network)
- Placing and routing a LQFP-48 MCU and a large RF/GSM module
- SIM socket and ESD protection circuitry
- Antenna connector (U.FL) placement
- Generating a BOM, Gerbers, drill and position files from KiCad

---

## Credits

The schematic is based on this tutorial video, which I followed and recreated as closely as I could:
[YouTube reference video](https://www.youtube.com/watch?v=Uu_dOf1wdk0&list=PLxgq6Jtu7shQPHqYjKUVa28CmktTzHDLp&index=25)

---

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

## Author

**Srushti D Hebbar**
[GitHub](https://github.com/Srushti-D-Hebbar)
