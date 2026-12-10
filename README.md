# STM32F303 Motor Controller — Custom 2-Layer PCB Design

A complete two-layer printed circuit board (PCB) project designed in **Altium Designer** around the **STM32F303** ARM Cortex-M4 microcontroller for embedded motor control and peripheral interfacing. The repository includes the Altium project file, schematic sheet, PCB layout, custom symbol and footprint libraries, and 2D/3D hardware renders.

---

## Design Status

* **Verification:** Passes all **Altium Designer Design Rule Checks (DRC)** with zero clearance or electrical errors.
* **Fabrication Stage:** **Design-only prototype (not yet fabricated or bench-tested).** Physical prototyping, thermal/signal measurements, and minor layout revisions remain open prior to manufacturing.

---

## Repository Structure

```text
stm32f303-motor-controller-pcb/
├── stm32f303r.PrjPcb           # Master Altium Designer PCB project file
├── Sheet1_stm32f303.SchDoc     # Complete Altium schematic diagram
├── stm32f303().PcbDoc          # Two-layer PCB layout, routing & copper pours
├── Schlib1_stm32f303.SchLib    # Custom Altium schematic symbol library
├── PcbLib1_stm32f303.PcbLib    # Custom Altium PCB footprint library
├── schematic1.png              # Schematic capture render (Sheet 1)
├── schematic2.png              # Schematic capture render (Sub-circuits / Power & I/O)
├── pcb-2d.png                  # 2D top/bottom copper & silkscreen layout view
├── pcb-3d.png                  # 3D mechanical & component placement render
└── README.md                   # Project documentation
```

---

## Hardware & Design Highlights

* **Microcontroller Core:** Built around the **STM32F303** (ARM Cortex-M4) with dedicated decoupling networks, crystal oscillator circuitry, reset logic, and SWD programming/debugging headers.
* **Custom Component Libraries:** Created dedicated schematic symbols (`Schlib1_stm32f303.SchLib`) and verified IPC-compliant PCB footprints (`PcbLib1_stm32f303.PcbLib`) from manufacturer datasheets.
* **2-Layer PCB Layout & Signal Integrity:** Designed with solid ground polygon pours, thermal/ground via stitching, controlled trace widths for power and motor-drive paths, and custom Design Rule Check (DRC) clearances.

---

## Schematic & PCB Renders

### Schematic Capture
![Schematic View 1](schematic1.png)

![Schematic View 2](schematic2.png)

### 2D & 3D Board Layout
![2D PCB Layout](pcb-2d.png)

![3D PCB Render](pcb-3d.png)

---

## Design Tools

* **ECAD Software:** Altium Designer (Project Hierarchy, Schematic Capture, 2-Layer PCB Layout, Custom Libraries, DRC)
* **Target MCU:** STMicroelectronics STM32F303 Series

---

## Author

**Mehmet Tosun**  
Electronics and Communications Engineering — Yıldız Technical University  
[LinkedIn](https://www.linkedin.com/in/mehmet-tosun-850849379)
