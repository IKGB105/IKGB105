# Power Electronics & Motor Drives
[My webpage](https://ikgb105.github.io/) · [LinkedIn](https://www.linkedin.com/in/iker-emiliano-garcia-barrera/) · [CV (PDF)](https://ikgb105.github.io/CV.pdf)

Electronics Engineering student at UAA (7th semester, GPA 9.5/10), focused on power electronics and motor drives for electric and automotive systems: inverters, gate drive, control loops, and the PCBs and firmware that make them work on real hardware.

**Aguascalientes, Mexico**

---

## What I'm doing

I build power and control hardware end to end: simulate it in LTspice, lay it out in KiCad, check it thermally in COMSOL, then bring it up on the bench and find out what the simulation missed. This semester that meant a three-phase inverter verified on a prototype and an analog state-observer motor controller, built and running.

That systems-first instinct came from building a safety-interlock prototype for a food manufacturing plant — a hardware relay in a machine's start circuit, driven by firmware and a web API.

Spend most of my time on:
- Power electronics: three-phase inverters, SPWM with dead-time, isolated gate drive, buck/linear regulators, hot-swap protection
- Control: state-space design, pole placement, state observers, analog PID
- PCB design in KiCad — schematic capture through fabrication-ready routing
- Thermal validation with COMSOL FEM, and bring-up/debug of real hardware — not just simulation
- Embedded systems (STM32 F4/H5, FreeRTOS, Linux SBCs) and hardware/firmware/software integration

---

## Main projects

**These line up most with where I'm headed:**

### Motor Drives & Control

- **[Three-Phase Inverter](https://github.com/IKGB105/Three-Phase-Inverter)** — Team project (with [Orlando Contreras](https://github.com/DasReyxr) and [Kevin Lara](https://github.com/Gyonyu)): DC-to-three-phase inverter for an electric machines course. Sine-PWM from a lookup table on the STM32H5's advanced timer, complementary outputs with hardware dead-time, IR2110 half-bridge drivers behind optocoupler isolation. We fixed shoot-through and got all three phases working on a protoboard prototype (tested without load so far). I finished the schematic and routed the power PCB, power planes and high-current paths included; the PCB hasn't been fabricated yet.
- **[Analog Motor Position Mirroring](https://github.com/IKGB105/Analog-Motor-Position-Mirroring)** — Team project (same team): a DC motor copies the angle of a reference potentiometer using state feedback by pole placement and a full-order observer built entirely from op-amps, so velocity is estimated without a tachometer. I characterized the motor and did the control calculations; the team built the protoboard version, we designed the PCB together, and I soldered it.
- **[Analog PID Control of a Series RLC Circuit](https://github.com/IKGB105/PID-RLC)** — Team project (same team): op-amp PID designed by root locus / pole placement to remove the ~53% step-response overshoot of an underdamped RLC plant.

### ARM Processor PCB Design (KiCad)
[STM32F446-Bovine-DevBoard](https://github.com/IKGB105/STM32F446-Bovine-DevBoard)

Designed and routed a 2-layer PCB around an ARM Cortex-M MCU (QFP package), from schematic capture through final routing. Board includes:
- USB connector for power and programming
- 4 user pushbuttons plus a dedicated reset
- 8 status LEDs
- Expansion headers for BOOT mode selection, a camera interface, and general I/O

Used a ground pour across the stackup to keep return paths short on a design that doesn't have the luxury of a dedicated internal ground plane, plus a DC power-integrity pass on the board's power delivery network. Fully routed with fabrication-ready Gerbers and drill files — this one is designed to actually be built, not just simulated.


### RF & Signal Integrity
- **[nRF905 RF Transceiver PCB](https://github.com/IKGB105/NRF905)** — Team project: 433/868/915MHz RF front-end around the Nordic nRF905, with a differential loop-antenna matching network (L/C). Sliced the matching-network trace out of the routed board (KiCad → Gerbers) and ran an S-parameter/impedance FDTD simulation in openEMS to see how the network actually behaves across the band, not just on paper. I wrote the SPI driver on an Orange Pi, tested the boards, and pushed the 915 MHz link until it streamed the Bad Apple video between them.

### Power Electronics — SPICE, PCB & Thermal FEM
Designs spanning linear/switching supplies and hot-swap protection, documented as an honest engineering logbook: every result marked calculated, simulated, or pending.

- **[Adjustable LM317 Power Supply](https://github.com/IKGB105/LM317-Adjustable-PowerSupply)** — Full design loop: LTspice simulation of the adjustable topology, KiCad PCB layout, COMSOL thermal FEM study of the regulator's worst-case temperature. The simulation step caught a real 76mV arithmetic error in an earlier hand calculation before it propagated into the thermal analysis.
- **[Adjustable LM2596 Buck Converter](https://github.com/IKGB105/LM2596-Adjustable-Buck-Converter)** — Companion project built for hands-on KiCad layout practice (trace sizing, ground-plane strategy, via stitching). A COMSOL thermal sweep found the real thermal limit wasn't the regulator IC — it was the catch diode, root-caused to an isolated ground via at its anode; fix proposed, not yet built.
- **[Hot-Swap eFuse (LTC4215)](https://github.com/IKGB105/EFUSE-LTC4215-HotSwap)** — 12V hot-swap front-end: controlled inrush, latching overcurrent shutdown, auto-retry undervoltage lockout, validated in LTspice against the IC's own startup-delay behavior. A coupled electrical-thermal COMSOL model found the copper pours themselves were the dominant heat source at the rated 15A — not the MOSFET or sense resistor — driving a lower, thermally-safe continuous-current recommendation.
- **[eFuse Telemetry Front-End (STM32)](https://github.com/IKGB105/EFUSE-LTC4215-Telemetry-STM32)** — STM32F411 I2C telemetry front-end for the LTC4215 eFuse above: the embedded side of the same power-delivery problem, reading real current/voltage/fault state off the hot-swap controller.
- **[Power Electronics PCBs](https://github.com/IKGB105/PCBs-POWER-ELECTRONICS)** — Four coursework PCBs (SCR/thyristor firing controller, buck converter, STM32-controlled Class D amplifier, two-board protected voltage supply with short-circuit protection), each fully routed and rendered.

### IoT Safety Checklist & Hardware Interlock System (Raspberry Pi / Node.js)
[IOT-Safety-Checklist](https://github.com/IKGB105/IOT-Safety-Checklist)

Prototype built for a food manufacturing plant, tested end to end; full production rollout is still pending. Digitizes pre-shift machine safety checklists and physically interlocks machine startup — a Shelly smart relay wired into the start-button circuit only closes after the checklist is approved. Runs fully offline on a Raspberry Pi acting as its own:
- WiFi access point
- Web server
- REST API

Also includes:
- Photo evidence capture
- Automatic WhatsApp alerts
- Audited supervisor override flow

This is my strongest example of full-stack integration — hardware, firmware, and software working together outside a class assignment. It's the project that made me want to keep working across the whole stack instead of picking just one.

### Robotic Arm Controlled by Vision — [OPI-Robotic-Arm-Control-Vision](https://github.com/IKGB105/OPI-Robotic-Arm-Control-Vision)
Team project: a 4-servo arm copies a person's arm in real time, with no glove or sensors. A phone streams video over USB to an Orange Pi 4 Pro (RK3588), MediaPipe finds the pose and hand landmarks, and I wrote the vision math that turns them into servo angles (vectors and dot products for shoulder and elbow, shoulder-line rotation for the base, thumb–index distance for the gripper).

### IK-Dron — 5" FPV Racing Drone
[IK-Dron](https://github.com/IKGB105/IK-Dron)

Team project (with [Orlando Contreras](https://github.com/DasReyxr)): diagnosed and flew a 5" racing drone after its original flight controller suffered an unrecoverable hardware failure. Migrated to a SpeedyBee F405 V4 stack on BetaFlight, then root-caused a "won't lift off, then disarms on takeoff" failure via the flight controller's CLI to a propeller/motor-rotation mismatch tripping BetaFlight's runaway-takeoff protection. Full day-by-day build log and a formal technical report included — real hardware/firmware debugging under a hard constraint (it has to actually fly).

### Outsider — Blackstar Amp Control (AI-Assisted Fork) — [Outsider-AI-FIX](https://github.com/IKGB105/Outsider-AI-FIX)
* An AI-assisted round of bug fixes and feature completions on a Linux GUI for controlling Blackstar ID-series guitar amplifiers over USB, forked from Jonathan Underwood's original, validated against a real Blackstar ID:15 TVP over the reverse-engineered USB protocol.


**Strong systems/embedded fundamentals — good supporting evidence:**
 * **RFID Access Control System (STM32F446)** — [RFID-Access-Control-using-STM32F446RETx](https://github.com/IKGB105/RFID-Access-Control-using-STM32F446RETx)

 * **FreeRTOS on STM32** — part of [UNI-CODES](https://github.com/IKGB105/PROYECTOS-UNI/tree/main/UNI-CODES).

 * **ARM Assembly** (13+ programs) — also in [UNI-CODES](https://github.com/IKGB105/PROYECTOS-UNI/tree/main/UNI-CODES).


**More academic / isolated-piece exercises — solid work, but narrower in scope than the above:**

 * **Booth Multiplier** (VHDL) — Part of the [VHDL-LABS](https://github.com/IKGB105/PROYECTOS-UNI/tree/main/VHDL-LABS/xilinx-labs/P7) coursework.

 * **IEEE-754 Floating-Point Calculator** (VHDL) — [IEEE-754-Calc-VHDL](https://github.com/IKGB105/PROYECTOS-UNI/tree/main/IEEE-754-Calc-VHDL)

 * **FFT in Python** — [Py-FFT-Upscaling](https://github.com/IKGB105/PROYECTOS-UNI/tree/main/Py-FFT-Upscaling)

 * **Transistor Amplifier Suite** (Python) — [transistor-designer-calculator](https://github.com/IKGB105/PROYECTOS-UNI/tree/main/transistor-designer-calculator)

 * **RISC-V Simulator** — [RISC-V-CPU-Designs](https://github.com/IKGB105/PROYECTOS-UNI/tree/main/RISC-V-CPU-Designs) — earlier computer-architecture coursework, kept for reference, not the current direction.

---

## Languages & Tools

**PCB & Power:** KiCad, LTspice, COMSOL (thermal FEM), IR2110 gate drive, SPWM/dead-time  
**Control:** state-space, pole placement, state observers, analog PID, MATLAB  
**Signal Integrity:** openEMS (FDTD), S-parameter/impedance analysis  
**Embedded Platforms:** STM32H5, STM32F411, STM32F446, Orange Pi, Raspberry Pi, Arduino, ESP32, AVR ATmega8515  
**Programming:** Python (simulators, automation), C (embedded), ARM Assembly, C++ (a bit), AVR Assembly  
**Tools & Debug:** Git, LaTeX, OpenOCD/GDB  
**Earlier coursework:** Verilog, VHDL, Amaranth HDL, Xilinx (ISE/Vivado, Spartan-6), Gowin EDA (Tang Nano 1K), GTKWave

---

## Stats (if that matters)

- 20+ completed projects
- 10+ PCBs designed and routed in KiCad
- 6 designs validated with LTspice/COMSOL/openEMS
- 1 full-stack hardware/software prototype built for a real plant
- ~10,000 lines of actual code (not counting exercises)
- 6 programming languages
- Cambridge English B2 certified
