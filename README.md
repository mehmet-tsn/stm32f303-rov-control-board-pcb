# STM32F303RCT6 Underwater Vehicle (ROV/AUV) Control PCB

A custom 2-layer embedded control board designed in **Altium Designer** around the **STM32F303RCT6** ARM Cortex-M4 microcontroller for unmanned underwater vehicles (**ROV/AUV**). The board integrates thruster ESC and servo PWM actuator channels, dual I2C sensor buses (IMU and depth/pressure sensor), a dedicated **NVIDIA Jetson Nano** UART interface for onboard computer vision, and a USB-powered 3.3V regulation stage.

---

## Technical Specifications

| Parameter | Specification |
| :--- | :--- |
| **Microcontroller** | STM32F303RCT6 (ARM Cortex-M4 with FPU, LQFP-64) |
| **Power Input & Regulation** | USB 5V Input (`J1`) to 3.3V via `AMS1117-3.3` LDO (`U2`) |
| **Propulsion & Actuators** | 4x Thruster ESC PWM (`PA0–PA3`), 4x Manipulator/Camera Servo PWM (`PC6–PC9`) |
| **Navigation & Sensor Buses** | 2x I2C with 4.7 kΩ Pull-Ups (IMU + Barometer/Depth Sensor), Lighting Control (`PA11`) |
| **Companion & Debug Ports** | Jetson Nano UART (`PC10/PC11`), Aux UART (`PC12/PD2`), 5-Pin SWD (`J7`) |
| **Clock & Controls** | External Crystal (`Y1`) with 18 pF Load Caps, `NRST` & User Buttons, `BOOT0` Jumper |
| **PCB Layer Stackup** | 2-Layer (Top & Bottom Copper with Ground Polygon Pours) |
| **EDA Software** | Altium Designer |

---

## Circuit & Board Previews

### Microcontroller & Peripherals Schematic
![Microcontroller Schematic](schematic1.png)

### Power Supply & Decoupling Schematic
![Power Supply Schematic](schematic2.png)

### 3D PCB View
![3D PCB View](pcb-3d.png)

### 2D PCB Layout
![2D PCB Layout](pcb-2d.png)

---

## PCB Design & Architecture Highlights

* **Power Integrity & Decoupling:** Dedicated `AMS1117-3.3` linear regulator with bulk filtering (`47 µF` input, `22 µF` output) and distributed ceramic decoupling capacitors across `VDD`, `VDDA/VREF+`, and `VBAT` pins to isolate MCU logic from thruster PWM switching noise.
* **High-Speed Crystal & Signal Routing:** External oscillator (`Y1`) and load capacitors (`C10`, `C11`) are placed immediately adjacent to `PF0/PF1` pins with short, matched traces to minimize clock jitter.
* **Grounding & Thermal Management:** Full top and bottom `GND` copper pours stitched with dense ground vias around the LQFP-64 package and perimeter mounting holes (`5–8`) to provide a low-impedance return path and EMI shielding inside compact underwater enclosures.
* **Modular Hardware Interfaces:** Dedicated pin headers with silkscreen designators for thruster ESCs (`J2`), servos (`J5`), Jetson Nano (`J6`), I2C IMU/depth sensors (`J3`, `J9`), lighting (`J4`), and SWD programming (`J7`).

---

## Repository Structure

```text
stm32f303-rov-control-board-pcb/
├── stm32_rov_controller.PrjPcb   # Altium Designer project file
├── stm32_rov_controller.SchDoc   # Multi-sheet schematics
├── stm32_rov_controller.PcbDoc   # 2-layer PCB layout file
├── schematic1.png                # MCU, sensor & thruster interfaces schematic
├── schematic2.png                # USB power & decoupling schematic
├── pcb-2d.png                    # 2D PCB layout render
├── pcb-3d.png                    # 3D PCB board render
└── README.md                     # Project documentation
```

---

## Author
**Mehmet Tosun**  
Electronics and Communications Engineering — Yıldız Technical University  
[LinkedIn](https://www.linkedin.com/in/mehmet-tosun-850849379)
**Mehmet Tosun**  
Electronics and Communications Engineering — Yıldız Technical University  
[LinkedIn](https://www.linkedin.com/in/mehmet-tosun-850849379)
