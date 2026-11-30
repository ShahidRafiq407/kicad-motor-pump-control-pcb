# KiCad Motor and Pump Control PCB Work

KiCad board work covering a motor-controller PCB and a separate soil-moisture prototype for automatic tubewell pump switching.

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
