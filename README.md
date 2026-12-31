# Hi, I'm Iker 👋
### Embedded Systems & Systems Integration — Automotive & Drones

[![Website](https://img.shields.io/badge/Website-ikgb105.github.io-0F3460?style=flat)](https://ikgb105.github.io/) [![LinkedIn](https://img.shields.io/badge/LinkedIn-Iker_García-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/iker-emiliano-garcia-barrera/) [![CV](https://img.shields.io/badge/CV-PDF-E94560?style=flat)](https://ikgb105.github.io/CV.pdf) ![Location](https://img.shields.io/badge/Aguascalientes,_Mexico-555?style=flat)

Electronics Engineering student at UAA (7th semester, GPA 9.5/10). I like the whole system: the motor drive, the power stage, the firmware and the sensors working together on real hardware. I simulate in LTspice, lay out in KiCad, check thermals in COMSOL, then bring it up on the bench and find what the simulation missed. Every project below says what's verified on hardware and what's still pending.

| 14 | 6 | 1 | 9.5 / 10 | B2 |
|:---:|:---:|:---:|:---:|:---:|
| PCBs designed in KiCad | designs validated in simulation<br><sub>LTspice · COMSOL FEM · openEMS</sub> | FPV drone flown<br><sub>BetaFlight</sub> | GPA | Cambridge English<br><sub>certified</sub> |

---

## Featured projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/IKGB105/Three-Phase-Inverter"><img src="assets/inverter.jpg" alt="Three-phase inverter PCB render"></a>

**[Three-Phase Inverter](https://github.com/IKGB105/Three-Phase-Inverter)** · *team*<br>
Sine-PWM from a lookup table on the STM32H5's advanced timer, complementary outputs with hardware dead-time, IR2110 gate drivers behind opto-isolation. We fixed shoot-through and got all three phases running on a protoboard (no load yet). I did the schematic and routed the power PCB (not fabricated yet).

`STM32H5` `SPWM` `gate drive` `KiCad`
</td>
<td width="50%" valign="top">
<a href="https://github.com/IKGB105/Analog-Motor-Position-Mirroring"><img src="assets/motor-mirroring.jpg" alt="Analog motor position controller PCB render"></a>

**[Analog Motor Position Mirroring](https://github.com/IKGB105/Analog-Motor-Position-Mirroring)** · *team*<br>
A DC motor copies the angle of a reference pot using pole-placement state feedback and a full-order observer built entirely from op-amps, so velocity is estimated with no tachometer. I characterized the motor and did the control design; we designed the PCB together and I soldered it.

`state-space` `observer` `op-amps` `KiCad`
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/IKGB105/OPI-Robotic-Arm-Control-Vision"><img src="assets/robotic-arm.jpg" alt="Robotic arm copying a person's arm in the lab"></a>

**[Robotic Arm Controlled by Vision](https://github.com/IKGB105/OPI-Robotic-Arm-Control-Vision)** · *team*<br>
A 4-servo arm copies a person's arm in real time, no glove or sensors. A phone streams over USB to an Orange Pi 4 Pro (RK3588) running MediaPipe; I wrote the vision math that turns pose and hand landmarks into servo angles.

`Python` `MediaPipe` `Orange Pi` `servo control`
</td>
<td width="50%" valign="top">
<a href="https://github.com/IKGB105/IK-Dron"><img src="assets/ik-dron.jpg" alt="5-inch FPV drone"></a>

**[IK-Dron — 5" FPV Drone](https://github.com/IKGB105/IK-Dron)** · *team*<br>
The original flight controller died, so we migrated to a SpeedyBee F405 V4 on BetaFlight. Root-caused a "disarms on takeoff" failure from the CLI to a prop/motor-direction mismatch tripping runaway-takeoff protection. Flew it, then added altitude hold with the onboard barometer.

`BetaFlight` `STM32F405` `debugging` `build log`
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/IKGB105/EFUSE-LTC4215-HotSwap"><img src="assets/efuse-fem.jpg" alt="COMSOL thermal map of the eFuse board at 15 A"></a>

**[Hot-Swap eFuse (LTC4215)](https://github.com/IKGB105/EFUSE-LTC4215-HotSwap)**<br>
12 V hot-swap front-end: controlled inrush, latching overcurrent, UVLO with auto-retry, validated in LTspice. A coupled electrical-thermal COMSOL model showed the copper pours, not the MOSFET, were the main heat source at 15 A. Paired with an [STM32 I²C telemetry board](https://github.com/IKGB105/EFUSE-LTC4215-Telemetry-STM32).

`LTspice` `COMSOL FEM` `KiCad` `STM32`
</td>
<td width="50%" valign="top">
<a href="https://github.com/IKGB105/NRF905"><img src="assets/nrf905.jpg" alt="nRF905 RF transceiver PCB render"></a>

**[nRF905 RF Transceiver PCB](https://github.com/IKGB105/NRF905)** · *team*<br>
433/868/915 MHz front-end around the Nordic nRF905 with a differential loop-antenna L/C matching network, checked with an openEMS FDTD simulation of the routed trace. I wrote the SPI driver on an Orange Pi, tested the boards and pushed the 915 MHz link until it streamed Bad Apple between them.

`RF` `openEMS` `SPI` `Orange Pi`
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/IKGB105/STM32F446-Bovine-DevBoard"><img src="assets/bovine.jpg" alt="STM32F446 dev board render"></a>

**[STM32F446 Dev Board (ArmVaquita)](https://github.com/IKGB105/STM32F446-Bovine-DevBoard)**<br>
2-layer board around an STM32F446 in QFP: USB power/programming, buttons, LEDs, BOOT/camera/I/O headers. Ground pour for short return paths and a DC analysis of the power-delivery network. Fabrication-ready Gerbers and drill files.

`KiCad` `STM32F4` `PDN (DC)` `Gerbers`
</td>
<td width="50%" valign="top">

**[IoT Safety Checklist & Hardware Interlock](https://github.com/IKGB105/IOT-Safety-Checklist)**<br>
Prototype for a food manufacturing plant, tested end to end (production rollout pending). Digitizes pre-shift machine checklists and physically interlocks startup: a Shelly relay in the start-button circuit only closes after the checklist is approved. Runs offline on a Raspberry Pi as its own Wi-Fi access point, web server and REST API, with photo evidence, WhatsApp alerts and an audited supervisor override.

This is the project that made me want to work across the whole stack instead of picking one piece.

`Raspberry Pi` `Node.js` `REST API` `relay interlock`
</td>
</tr>
</table>

### More boards

<table>
<tr>
<td align="center" width="33%"><a href="https://github.com/IKGB105/LM317-Adjustable-PowerSupply"><img src="assets/g-lm317.jpg" alt="LM317 power supply"></a><br><b>LM317 Adjustable Supply</b><br><sub>LTspice + KiCad + COMSOL. Simulation caught a 76 mV hand-calc error</sub></td>
<td align="center" width="33%"><a href="https://github.com/IKGB105/LM2596-Adjustable-Buck-Converter"><img src="assets/g-lm2596.jpg" alt="LM2596 buck thermal map"></a><br><b>LM2596 Buck Converter</b><br><sub>Thermal limit was the catch diode, not the IC: traced to an isolated ground via</sub></td>
<td align="center" width="33%"><a href="https://github.com/IKGB105/EFUSE-LTC4215-Telemetry-STM32"><img src="assets/g-telemetry.jpg" alt="eFuse telemetry board"></a><br><b>eFuse Telemetry (STM32F411)</b><br><sub>Reads current, voltage and fault state off the LTC4215 over I²C</sub></td>
</tr>
<tr>
<td align="center"><a href="https://github.com/IKGB105/PCBs-POWER-ELECTRONICS/tree/main/scr-controller"><img src="assets/g-scr.jpg" alt="SCR controller"></a><br><b>SCR Phase-Control Board</b><br><sub>Thyristor firing controller · <a href="https://github.com/IKGB105/PCBs-POWER-ELECTRONICS">Power Electronics PCBs</a></sub></td>
<td align="center"><a href="https://github.com/IKGB105/PCBs-POWER-ELECTRONICS/tree/main/power-supply-protected"><img src="assets/g-power-supply.jpg" alt="Protected power supply"></a><br><b>Protected Power Supply</b><br><sub>Two boards (power + control) with short-circuit protection. Same repo also has a 24→120 V boost and an STM32 Class D amp</sub></td>
<td align="center"><a href="https://github.com/IKGB105/PID-RLC"><img src="assets/g-pid.jpg" alt="Analog PID board"></a><br><b>Analog PID for an RLC Plant</b><br><sub>Op-amp PID by root locus, removes the ~53% step overshoot · <i>team</i></sub></td>
</tr>
</table>

### Also here

- **[RFID Access Control (STM32F446)](https://github.com/IKGB105/RFID-Access-Control-using-STM32F446RETx)**: RC522 reader on a Nucleo, ID validation, outputs and a web dashboard.
- **[PROYECTOS-UNI](https://github.com/IKGB105/PROYECTOS-UNI)**: coursework with history. [FreeRTOS on STM32 and 13+ ARM assembly programs](https://github.com/IKGB105/PROYECTOS-UNI/tree/main/UNI-CODES), [RISC-V CPU](https://github.com/IKGB105/PROYECTOS-UNI/tree/main/RISC-V-CPU-Designs), [IEEE-754 calculator in VHDL](https://github.com/IKGB105/PROYECTOS-UNI/tree/main/IEEE-754-Calc-VHDL), [Booth multiplier](https://github.com/IKGB105/PROYECTOS-UNI/tree/main/VHDL-LABS/xilinx-labs/P7), [FFT in Python](https://github.com/IKGB105/PROYECTOS-UNI/tree/main/Py-FFT-Upscaling), [transistor amplifier designer](https://github.com/IKGB105/PROYECTOS-UNI/tree/main/transistor-designer-calculator), [Open6009 DAQ driver](https://github.com/IKGB105/PROYECTOS-UNI/tree/main/Open6009).
- **[COMSOL-Simulations](https://github.com/IKGB105/COMSOL-Simulations)**: thermal FEM from the power projects plus RF/EM coursework (cavities, waveguides, skin effect).
- **[Py-ComplexCalc](https://github.com/IKGB105/Py-ComplexCalc)**: GUI solver for n×n complex/phasor linear systems.
- **[Tailscale + WARP on ARM SBCs](https://github.com/IKGB105/ORANGEPI-tailscale-warp-tun-conflict)**: fix for the single-TUN kernel conflict via WARP's SOCKS5 proxy mode.

---

## Languages & Tools

![C](https://img.shields.io/badge/C-A8B9CC?style=flat&logo=c&logoColor=black) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black) ![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat&logo=nodedotjs&logoColor=white) ![STM32](https://img.shields.io/badge/STM32-03234B?style=flat&logo=stmicroelectronics&logoColor=white) ![KiCad](https://img.shields.io/badge/KiCad-314CB0?style=flat&logo=kicad&logoColor=white) ![MATLAB](https://img.shields.io/badge/MATLAB-E16737?style=flat) ![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-A22846?style=flat&logo=raspberrypi&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black) ![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white) ![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=flat&logo=latex&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)

| Area | Tools |
|---|---|
| **PCB & power** | KiCad, LTspice, COMSOL (thermal FEM), IR2110 gate drive, SPWM with dead-time, hot-swap protection |
| **Control** | State-space, pole placement, state observers, analog PID, root locus, MATLAB, Jupyter |
| **Embedded** | STM32 (H5, F4) with CubeMX/HAL, FreeRTOS, OpenOCD/GDB, BetaFlight, Orange Pi, Raspberry Pi, Arduino, ESP32, AVR |
| **Software** | C, Python, JavaScript/Node.js (REST APIs), ARM & AVR assembly, C++ (some), MediaPipe |
| **RF & EM simulation** | openEMS (FDTD), COMSOL RF/EM, Webots (drone sim) |
| **Earlier coursework** | Verilog, VHDL, Amaranth HDL, Xilinx ISE/Vivado, Gowin EDA, GTKWave |
