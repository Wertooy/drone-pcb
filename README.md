# drone-pcb
# Custom Flight Controller PCB for a Quadcopter

Designing and building my own microcontroller PCB and a quadcopter around it.
A single custom board replaces messy wiring between separate modules,
reducing weight and improving reliability.

**Mentor:** Amir Saulebek · **Started:** November 2026

## Goals
- Design a schematic and PCB in KiCad
- Verify the design in simulation before manufacturing
- Order the board, assemble the drone and test it

## Planned hardware
- Microcontroller
- IMU (gyroscope + accelerometer)
- Power circuit (battery → regulated voltage)
- Motor control (4 motors)
- Frame (FR4 or similar), motors, propellers, battery

## Roadmap
- [x] Project concept & presentation
- [ ] Component selection
- [ ] Schematic (KiCad)
- [ ] PCB layout
- [ ] Simulation
- [ ] Manufacturing (Almaty / China)
- [ ] Assembly & testing

## Development log
### 2026-12-11
- Presented project concept to mentor, got approval to start KiCad design
- Created this repository
- Completed KiCad tutorial (DigiKey, parts 1–5): schematic, symbols, fields, footprints, 3D models
- Practice project: water alarm circuit
- Problems solved: arc edit modes, KiCad 10 UI differences, 3D model alignment (SnapEDA model)
- Started draft schematic: MCU, IMU, power, motor drivers (components not final)
