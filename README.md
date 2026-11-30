# KiCad Motor and Pump Control PCB Work

KiCad board work covering a motor-controller PCB and a separate soil-moisture prototype for automatic tubewell pump switching.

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
