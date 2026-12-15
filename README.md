# Smart Automatic Cat Feeder

### Custom PCB Design | Embedded Systems | IoT | Electromechanical Integration

![Status](https://img.shields.io/badge/Status-Hardware%20Bring--up-orange) ![PCB](https://img.shields.io/badge/PCB-4%20Layer-blue) ![MCU](https://img.shields.io/badge/MCU-ESP32-green) ![EDA](https://img.shields.io/badge/EDA-KiCad-blue)

## Project Overview

The Smart Automatic Cat Feeder is an independently developed embedded electromechanical system intended to automate pet feeding through scheduled and remotely initiated dispensing, weight-based portion control, and food inventory monitoring.

The project is designed from the ground up, including system architecture, component selection, schematic capture, multilayer PCB layout, fabrication, surface-mount assembly, and hardware bring-up. Subsequent development will focus on embedded firmware, wireless connectivity, mechanical integration, and system-level validation.

The primary engineering objective is to develop a functional prototype while gaining practical experience across the electronic product development lifecycle.

> **Current status:** The custom PCB has been fabricated, manual assembly is underway, and the initial 3.3 V power supply has been successfully tested. Full system functionality has not yet been validated.

<!-- Add a photograph of the assembled PCB or KiCad 3D render here.
![Custom feeder PCB](docs/images/pcb-render.png)
-->

## Table of Contents

- [System Capabilities](#system-capabilities)
- [System Architecture](#system-architecture)
- [Hardware Design](#hardware-design)
- [PCB Design](#pcb-design)
- [Manufacturing and Assembly](#manufacturing-and-assembly)
- [Experimental Results](#experimental-results)
- [Firmware Development](#firmware-development)
- [Mechanical Development](#mechanical-development)
- [Development Roadmap](#development-roadmap)
- [Repository Organization](#repository-organization)
- [Engineering Skills](#engineering-skills)

## System Capabilities

| Capability | Intended implementation | Status |
| --- | --- | --- |
| Scheduled feeding | Battery-backed real-time clock and firmware scheduler | Planned; RTC circuitry designed |
| Remote feeding | ESP32 wireless communication and user interface | Planned |
| Automatic portion control | Dispensing motor with load cell feedback | Hardware designed; validation pending |
| Food inventory monitoring | Independent hopper load cell | Hardware designed; validation pending |
| Manual feeding | Physical push button | Hardware designed |
| Lid position detection | Mechanical SPDT switch | Hardware designed |
| Motorized dispensing | Stepper-driven auger mechanism | Driver circuitry designed; integration pending |
| USB programming | USB-C data interface | Hardware designed; validation pending |
| Protected power distribution | 12 V input protection and regulated 3.3 V supply | Initial regulator output verified |

## System Architecture

The ESP32 serves as the central controller, interfacing with the dispensing mechanism, weight measurement circuits, timing hardware, and user controls.

```mermaid
flowchart TD
    P[12 V DC input] --> A[Input protection and filtering]
    A --> B[3.3 V buck regulator]
    A --> D[DRV8825 stepper driver]
    B --> M[ESP32 controller]
    B --> H1[HX711: portion measurement]
    B --> H2[HX711: inventory measurement]
    L1[Portion load cell] --> H1
    L2[Hopper load cell] --> H2
    H1 --> M
    H2 --> M
    R[Battery-backed RTC] <--> M
    U[USB-C data interface] <--> M
    S[Manual button and lid switch] --> M
    M --> D
    D --> E[Stepper motor and auger]
    M <-.-> W[Planned wireless interface]
```

*Functional architecture; this diagram is not a pin-level schematic. Wireless functionality and closed-loop dispensing remain development targets.*

## Hardware Design

### Main Components

| Component | Function |
| --- | --- |
| ESP32 module | Embedded processing and wireless connectivity |
| TPS54202 | 3.3 V step-down DC-DC regulator |
| DRV8825 | Stepper motor current regulation and motion control |
| HX711 (2) | 24-bit load cell analog-to-digital conversion |
| P-channel MOSFET | Reverse-polarity protection |
| BZT52C9V1 | MOSFET gate-voltage protection |
| TVS diode | Input transient suppression |
| Real-time clock and coin cell | Timekeeping during main power interruptions |
| USB-C connector | Programming and data communication |
| SPDT switch | Lid position sensing |

### Power Distribution and Protection

The board is designed around a nominal 12 V DC supply. The input stage incorporates reverse-polarity protection, transient suppression, fusing, and bulk capacitance. These features are intended to protect downstream electronics from common supply faults and disturbances; their protective performance has not yet been experimentally characterized.

A P-channel MOSFET provides a low-loss alternative to a conventional series protection diode. A Zener diode limits gate-to-source voltage. The TPS54202 synchronous buck converter generates the nominal 3.3 V logic rail and has a rated output capability of up to 2 A, subject to component selection, layout, and thermal conditions.

Design considerations include switching-current loop area, local decoupling, supply return paths, and separation of motor-related disturbances from sensitive measurement circuitry.

### Embedded Controller and USB-C

The ESP32 module provides the processing resources and wireless hardware required for local control and future remote operation. The design includes a USB-C data interface with configuration-channel pull-down resistors, ESD protection, and differential routing of the USB data signals. The USB interface is intended for data/programming rather than powering the complete feeder.

Future bring-up will verify boot behavior, programming connectivity, peripheral interfaces, and wireless operation. The PCB includes antenna clearance considerations to support RF performance.

### Stepper Motor Control

The DRV8825 driver is intended to operate a stepper motor coupled to an auger-based food dispensing mechanism. STEP and DIR signals allow the controller to command motion, while the driver regulates winding current using external current-sense resistors. The design uses 0.2 ohm sense resistors.

Motor current limits, thermal performance, enable/sleep behavior, and fault handling must be verified before sustained operation. The final dispensing algorithm will use measured food mass rather than relying exclusively on a fixed number of motor steps.

### Weight Measurement

Two independent HX711 measurement circuits are designed to interface with four-wire load cells. Each load cell provides a differential bridge signal that is amplified and digitized by its corresponding HX711.

- **Portion measurement:** measures dispensed food mass to support closed-loop feeding.
- **Inventory measurement:** estimates remaining food in the storage hopper.

The analog supply includes filtering and decoupling to reduce measurement disturbances. Planned validation includes tare calibration, known-mass calibration, repeatability, drift, and noise measurements with the motor both idle and operating. The ADC's nominal 24-bit resolution should not be interpreted as achieved system accuracy.

### Timing and User Inputs

A battery-backed RTC is intended to preserve time across power interruptions and support scheduled feeding without requiring a continuous network connection. A manual feed button provides a local control interface, while a lid switch enables firmware to monitor the enclosure state. Exact behavior during lid opening and power recovery will be defined and tested during firmware development.

## PCB Design

The custom PCB was designed in KiCad, including schematic capture, footprint selection and creation, component placement, routing, and manufacturing output preparation.

### Four-Layer Stackup

| Layer | Function |
| --- | --- |
| Top | Component placement and primary signal routing |
| Inner 1 | Ground reference plane |
| Inner 2 | Power distribution plane |
| Bottom | Additional signal routing |

The ground reference plane supports controlled return paths and the power layer simplifies distribution of supply rails. The board is approximately 120 × 70 mm, based on the design-stage dimensions. Components are placed on the top side to simplify manual assembly.

### Layout Considerations

- USB differential pair routing and length matching considerations.
- ESP32 antenna keep-out region.
- Local bypass capacitors near integrated circuits.
- Switching regulator and motor driver power routing.
- Sensitive differential load cell input routing.
- Thermal considerations for power components and exposed pads.
- Custom schematic symbols and footprints derived from component documentation.
- Breakaway sensor-board features considered during PCB development.
- Electrical rule checks, design rule checks, and fabrication constraints.

<!-- Suggested figures:
![PCB schematic](docs/images/schematic.png)
![PCB layout](docs/images/pcb-layout.png)
![PCB stackup](docs/images/stackup.png)
-->

## Manufacturing and Assembly

The custom PCB has been fabricated and is being populated manually using solder paste and hot-plate reflow. Manual assembly was selected to reduce prototype costs and gain direct experience with surface-mount manufacturing.

The bring-up approach is to assemble and test functional subsystems incrementally rather than populate the entire board before applying power. This makes it easier to isolate soldering defects, incorrect component placement, shorts, and supply issues.

The recommended assembly workflow is:

1. Inspect bare PCB and verify critical footprints.
2. Populate input protection and regulator circuitry.
3. Check for shorts and verify supply polarity before energizing.
4. Measure regulated rail voltage and characterize supply behavior.
5. Populate and verify the ESP32 and programming interface.
6. Bring up timing hardware, sensors, and motor driver individually.
7. Integrate mechanical components and conduct system-level tests.

<!-- Add actual fabrication and assembly photographs here. -->

## Experimental Results

### Initial Power Supply Bring-Up

The first reported electrical validation was performed on the power distribution subsystem. With a measured input of 12.5 V, the nominal 3.3 V rail measured 3.27 V.

| Parameter | Target / nominal | Measured |
| --- | ---: | ---: |
| DC input | 12 V | 12.5 V |
| Logic supply | 3.30 V | 3.27 V |
| Logic supply deviation | 0 V | -0.03 V |
| Relative output deviation | 0% | -0.91% |

The relative deviation is calculated as:

```text
(3.27 - 3.30) / 3.30 × 100 = -0.91%
```

This result confirms that the initial regulator circuitry produced a voltage close to its nominal target under the reported test conditions. It does not establish load regulation, ripple, efficiency, thermal stability, transient response, or protection effectiveness. Test load and measurement uncertainty have not been documented here.

### Validation Plan

| Subsystem | Planned measurement or test | Status |
| --- | --- | --- |
| 3.3 V regulator | Initial DC output voltage | Verified |
| Power supply | Ripple, load regulation, efficiency, temperature | Pending |
| Input protection | Controlled reverse-polarity and transient validation | Pending |
| ESP32 | Boot, programming, GPIO and wireless connectivity | Pending confirmation |
| Motor driver | Current limit, motion, fault handling and temperature | Pending confirmation |
| Load cells | Calibration, linearity, repeatability and drift | Pending confirmation |
| RTC | Timekeeping and backup operation | Pending confirmation |
| Complete feeder | Portion accuracy, dispensing reliability and recovery | Pending |

<!-- Add a photograph of the multimeter measurement and future oscilloscope captures here. -->

## Firmware Development

The planned firmware architecture separates peripheral drivers from application logic to simplify debugging and future expansion. The framework and final implementation details are not yet specified.

Proposed modules include motor control, load cell acquisition and calibration, RTC scheduling, wireless communication, configuration storage, and fault management.

### Proposed Feeding State Machine

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Precheck: Scheduled or manual request
    Precheck --> Dispensing: Valid request
    Precheck --> Fault: Unsafe or invalid condition
    Dispensing --> Settling: Target approached
    Settling --> Dispensing: Additional food needed
    Settling --> Complete: Target reached
    Dispensing --> Fault: Timeout or detected fault
    Complete --> Idle: Record feeding event
    Fault --> Idle: Safe recovery
```

A planned closed-loop dispensing sequence will tare the portion sensor, command incremental motor movement, allow the measured weight to settle, and compare the result against the target portion. Timeouts, maximum dispensing limits, and fault handling will be incorporated to prevent uncontrolled feeding. The final control algorithm will be tuned experimentally to account for food size, mechanical delay, and measurement noise.

### Planned Wireless Features

The ESP32 wireless interface is intended to support remote feeding requests, schedule configuration, inventory monitoring, and feeding status. The final communication protocol and user interface have not yet been selected. Authentication, safe offline behavior, and recovery after network interruptions are important development requirements.

## Mechanical Development

The planned mechanical system consists of a food storage hopper, a motor-driven auger, a dispensing outlet, and load cell mounting structures. Mechanical development will focus on repeatable food delivery, minimizing jams, isolating weighing structures from unintended loads, and allowing cleaning and maintenance.

Food-contact materials, pinch-point protection, enclosure design, and safe operation around pets must be evaluated before unattended use. The prototype is not yet validated for unattended feeding.

## Development Roadmap

- [x] Define system requirements and initial architecture.
- [x] Select major electronic components and review datasheets.
- [x] Complete custom schematic and four-layer PCB design.
- [x] Fabricate prototype PCB.
- [x] Begin manual surface-mount assembly.
- [x] Verify initial 3.3 V regulator output.
- [ ] Complete PCB assembly and subsystem bring-up.
- [ ] Verify ESP32 programming and peripheral communication.
- [ ] Characterize power supply and motor driver performance.
- [ ] Calibrate both load cell measurement channels.
- [ ] Implement local feeding control and scheduling firmware.
- [ ] Develop and integrate the mechanical dispensing assembly.
- [ ] Implement wireless monitoring and control.
- [ ] Validate portion accuracy, repeatability, and fault recovery.
- [ ] Document final hardware, firmware, and experimental results.

## Repository Organization

The following is a proposed repository structure. Paths should be updated to match the files actually published.

```text
smart-cat-feeder/
├── README.md
├── hardware/
│   ├── kicad/              # Schematic, PCB, project files
│   ├── libraries/          # Custom symbols and footprints
│   ├── manufacturing/      # Gerbers and drill files
│   └── bom/                # Bill of materials
├── firmware/               # Embedded source code and configuration
├── mechanical/             # CAD and mechanical design files
├── tests/                  # Hardware and firmware test procedures
├── results/                # Measurements, logs and plots
└── docs/
    ├── images/             # PCB renders, photographs and diagrams
    └── reports/            # Technical documentation
```

For hardware reproduction, publish the KiCad source files, custom libraries, BOM with manufacturer part numbers, and fabrication outputs. Firmware build and flashing instructions should be added once the implementation is available. Do not commit wireless credentials, private keys, or other secrets.

## Engineering Skills

- Embedded system architecture and hardware integration
- Analog and digital circuit design
- Four-layer PCB design using KiCad
- DC-DC power conversion and protection circuitry
- Microcontroller peripheral integration
- Stepper motor driver circuitry
- Load cell instrumentation and ADC interfacing
- Datasheet analysis and electronic component selection
- USB differential routing and ESD protection
- Design for manufacturing and assembly
- Surface-mount soldering and incremental hardware bring-up
- Electrical measurements, troubleshooting, and validation planning

## Author

**Tyler Kaan** — Electrical Engineering, University of California, Riverside

[LinkedIn](https://www.linkedin.com/in/tyler-kaan/)

## Project Status and Usage

This repository documents an engineering prototype under active development. Hardware and firmware may change as testing progresses. The system has not been certified or validated for unattended animal feeding. A repository license should be selected before distributing the design for reuse.
