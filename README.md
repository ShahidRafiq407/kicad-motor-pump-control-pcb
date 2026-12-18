# KiCad Motor and Pump Control PCB Work

KiCad board work covering a motor-controller PCB and a separate soil-moisture prototype for automatic tubewell pump switching.

**Full build guide:** wiring, parts list, firmware notes and bench photos are in the [complete KiCad Motor and Pump Control PCB Work guide on SMB Robotics](https://smbrobotic.com/robotics-build-guides/kicad-motor-and-pump-control-pcb-work/).

![KiCad isometric render of the motor-control board](assets/project.webp)

**Stage** · PCB design and prototype

## System overview

```mermaid
flowchart TD
    A["KiCad board work"] --> B["Motor-controller schematic and routed PCB"]
    B["Motor-controller schematic and routed PCB"] --> C["Board render, Gerbers and bill of materials"]
    A["KiCad board work"] --> D["Soil-moisture switching board"]
    D["Soil-moisture switching board"] --> E["Tubewell pump control prototype"]
```

## Project notes

- The motor-controller design includes a schematic, routed board, 3D render, Gerbers and a bill of materials.
- The separate pump PCB prototype uses soil moisture to decide when to switch the pump. The image shows the KiCad motor-board render.

## Components

| Component | Use | Verified model or detail |
| --- | --- | --- |
| ESP32 DevKitC-32E | Controller footprint on the motor-board design | RefDes U4 |
| L298N | Motor driver on the motor-board schematic | RefDes U5, Multiwatt-15 footprint |
| MP1584 power modules | Provide the logic and GSM module supply rails | Refs U1 and U2 in the schematic and BOM |
| Parallel LCD and keypad headers | Connect local display and controls | Motor-board design interfaces |
| GSM/4G header | Breaks out a serial communication module interface | RefDes CN1 |
| Soil moisture sensor and pump interface | Provide the input and output for the separate tubewell prototype | Separate prototype from the pictured motor board |

## Pin assignments

| Board | Signal | Pin | Notes |
| --- | --- | --- | --- |
| ESP32_U4 on KiCad motor board | L298N IN1 and IN3 | GPIO25 | Shared direction-control net in the motor-board reference. |
| ESP32_U4 on KiCad motor board | L298N IN2 and IN4 | GPIO26 | Shared direction-control net in the motor-board reference. |
| ESP32_U4 on KiCad motor board | L298N ENA and ENB | GPIO27 | Shared enable net in the motor-board reference. |
| ESP32_U4 on KiCad motor board | Parallel LCD RS and E | GPIO13 / GPIO14 | Register-select and enable, respectively. |
| ESP32_U4 on KiCad motor board | Parallel LCD D4, D5, D6, D7 | GPIO18 / GPIO19 / GPIO21 / GPIO22 | Four data nets, respectively. |
| ESP32_U4 on KiCad motor board | GSM UART RX and TX | GPIO16 / GPIO17 | Directions are from the ESP32 perspective. |
| ESP32_U4 on KiCad motor board | Keypad inputs 1–5 | GPIO32 / GPIO33 / GPIO23 / GPIO15 / GPIO2 | Ordered as in the schematic reference table. |
| ESP32_U4 on KiCad motor board | Stop input | GPIO35 | Motor-board input label in the reference table. |

## Setup and verification

1. Start with the KiCad motor-board schematic, then compare net labels on the 3D and layout views.
2. Review the matching connector pins and check continuity on an unpowered board, where available.
3. Treat the separate soil-moisture pump controller as a separate board. Keep its pinout open until the corresponding schematic is available.

## Configuration notes

- Pin source: Proteus_Wiring_Pin_Table.csv, SHA-256 prefix 21defbec82ac. This is the motor-board design reference, separate from the tubewell pump PCB.

## Release notes

- The design package includes the motor-board circuit, routed layout and BOM. The separate tubewell prototype is documented in the project description.

## Source files

- [source/design/Motor_PCB.kicad_pcb](source/design/Motor_PCB.kicad_pcb)
- [source/design/Motor_PCB.kicad_sch](source/design/Motor_PCB.kicad_sch)
- [source/design/Motor_PCB_Final_BOM.csv](source/design/Motor_PCB_Final_BOM.csv)

## Project images

![KiCad isometric rendering of the motor PCB.](assets/images/motor-board-3d-render.webp)
*KiCad isometric rendering of the motor PCB.*

![KiCad top rendering showing the motor PCB layout and component positions.](assets/images/motor-board-top-render.webp)
*KiCad top rendering showing the motor PCB layout and component positions.*

![Top view of the original KiCad motor-controller board design.](assets/motor-pcb-top.webp)
*Top view of the original KiCad motor-controller board design.*

## Built by SMB Robotics

This project was built and tested by [SMB Robotics](https://smbrobotic.com/), an engineering team in Pakistan. Browse more open builds in our [ESP32 project ideas we have actually built](https://smbrobotic.com/esp32-project-ideas/). Need a custom version? See our [custom robotics services](https://smbrobotic.com/custom-robotics-services/) and [custom PCB design services](https://smbrobotic.com/custom-pcb-design-services/).
