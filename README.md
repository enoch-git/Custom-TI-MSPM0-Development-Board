# ⚡ Custom TI MSPM0 Development Board

![Project Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)
![EDA Tool](https://img.shields.io/badge/KiCad-8.0%2B-blue?style=for-the-badge&logo=kicad)
![MCU](https://img.shields.io/badge/TI-MSPM0G3507-red?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-purple?style=for-the-badge)

> A robust, custom 2-layer mixed-signal printed circuit board (PCB) engineered in KiCad for rapid bare-metal prototyping and firmware development with the Texas Instruments **MSPM0G3507** (ARM Cortex-M0+) microcontroller.

---

## 📸 Project Visuals

### KiCad PCB Layout & 3D Render
*The top signal layer (`F.Cu`) routing and the complete 3D mechanical model generated from KiCad.*

| 2-Layer PCB Routing | 3D Board Render |
| :---: | :---: |
| /CS.png <br> `![KiCad PCB Layout](docs/images/kicad_layout.png)` | /CS@.png <br> `![KiCad 3D Render](docs/images/kicad_3d_render.png)` |

### Final Assembled Hardware
*The fabricated bare-metal PCB featuring RoHS-compliant HASL Lead-Free surface finish and fully assembled surface-mount (SMD) components.*

<!-- REPLACE THE LINE BELOW WITH A PHOTO OF YOUR PHYSICAL ASSEMBLED BOARD -->
![Physical Assembled Board Placeholder](docs/images/physical_board_assembled.jpg)

---

## 🛠️ Hardware Architecture & Specifications

This development platform was designed from the ground up to solve common prototyping bottlenecks by integrating stable power regulation, seamless serial communication, and accessible debugging interfaces directly onto the board.

| Feature | Technical Specification |
| :--- | :--- |
| **Microcontroller** | Texas Instruments MSPM0G3507 (ARM Cortex-M0+, 80MHz, 128KB Flash, 32KB SRAM) |
| **PCB Stackup** | 2-Layer Mixed-Signal Design (1.6mm FR4 Thickness) |
| **Power Delivery** | USB Type-C Interface with Configuration Channel (CC1/CC2) 5.1kΩ pull-downs |
| **Voltage Regulation** | Integrated 3.3V LDO Linear Regulator with Capacitive Pi-Filtering |
| **Serial Bridge** | On-board UART-to-USB Bridge for real-time serial communication and logging |
| **Debugging** | Dedicated Serial Wire Debug (SWD) Interface (SWDIO, SWCLK, GND, 3V3) |
| **Signal Integrity** | Uninterrupted Bottom Copper (`B.Cu`) Ground Plane to minimize EMI and loop inductance |
| **Surface Finish** | RoHS-Compliant HASL (Hot Air Solder Leveling) Lead-Free |

---

## 📐 System Design & Routing Strategy

### 1. Power Distribution Network (PDN)
The board draws 5V VBUS directly from the modern **USB-C interface**. To ensure clean, low-noise power for the mixed-signal ARM MCU:
* **CC Pull-Downs:** Dedicated 5.1kΩ resistors on CC1 and CC2 ensure proper power negotiation with standard USB-C host controllers and power delivery chargers.
* **LDO Step-Down:** A low-dropout linear regulator steps the 5V input down to a stable 3.3V logic level.
* **Decoupling & Filtering:** A combination of bulk electrolytic/tantalum capacitors and localized 0.1µF ceramic decoupling capacitors are placed immediately adjacent to every MCU power pin.

### 2. Mixed-Signal Layout & Ground Plane
To achieve professional signal integrity on a strict 2-layer budget:
* **Top Layer (`F.Cu`):** Dedicated to 95% of active signal routing, including high-speed USB differential pairs, UART communication lines, and GPIO breakouts.
* **Bottom Layer (`B.Cu`):** Configured as a continuous, uninterrupted **Ground (GND) Power Plane**. Signal traces on the bottom layer are strictly minimized to prevent slicing the return path of high-speed signals, effectively mitigating electromagnetic interference (EMI).

---

## 🔌 Pinout & Debug Interfaces

### SWD Debug Header
Designed for bare-metal programming using standard ARM debugging probes (e.g., TI-IET, ST-Link, Segger J-Link):

| Pin # | Signal Name | Description |
| :---: | :--- | :--- |
| **1** | `+3V3` | Target Voltage Reference / Power Output |
| **2** | `SWDIO` | Serial Wire Data Input/Output (Bi-directional) |
| **3** | `SWCLK` | Serial Wire Clock Input |
| **4** | `GND` | Common Ground Reference |

### UART Serial Bridge
Provides direct serial communication between the MSPM0 MCU and the host PC:
* **TXD:** Transmits telemetry and debug logs from the MCU to the USB host.
* **RXD:** Receives configuration payloads and commands from the USB host.

---

## 🗂️ Repository Structure

```text
├── docs/
│   ├── images/               # Placeholders for README visual assets
│   ├── schematics/           # Exported PDF schematics and block diagrams
│   └── MSPM0G3507_Datasheet/ # Reference documentation
├── gerbers/                  # Production-ready Gerber, Drill, BOM, and CPL files
├── hardware/
│   ├── Custom_Stm32_dev_board.kicad_pro  # Main KiCad Project File
│   ├── Custom_Stm32_dev_board.kicad_sch  # Schematic File
│   └── Custom_Stm32_dev_board.kicad_pcb  # PCB Layout File
└── README.md                 # Project Documentation (This File)
