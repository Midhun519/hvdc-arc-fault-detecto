# hvdc-arc-fault-detecto
Microcontroller-free analog signal processing circuit for real-time electrical arc fault detection and galvanic isolation in high-voltage DC systems.
# High-Speed 5-Stage Analog Arc Fault Detection Pipeline for 800V HVDC Buses

A high-speed, microcontroller-free analog signal processing pipeline designed to detect high-frequency electrical arcing ($\approx 250\text{ kHz}$) in $800\text{V}$ High-Voltage Direct Current (HVDC) power systems with sub-millisecond latency.

---

## 📌 Problem Statement
In High-Voltage Direct Current (HVDC) power systems (such as EV powertrains and solar microgrids), DC arcs lack natural zero-crossings, forming sustained, high-temperature plasma channels once ignited. Traditional overcurrent circuit breakers fail to detect series arc faults because the fault current is often lower than or equal to normal operating load currents. This project provides a hardware-level analog detection architecture to identify arc signatures and trigger fast protective isolation.

---

## 🏗️ 5-Stage Pipeline Architecture

1. **Stage 1: HVDC Capacitive Coupling & Schottky Clamping**
   * Blocks the $800\text{V}$ DC baseline using high-voltage AC coupling ($C_{\text{SENSE}}$).
   * Antiparallel Schottky diodes ($BAT54$) safely clamp transient voltages to $\pm 0.3\text{V}$ to protect downstream active electronics.

2. **Stage 2: Selective Active Bandpass Filter**
   * Configured as an active Multiple Feedback (MFB) / Sallen-Key bandpass filter centered at $f_0 = 250\text{ kHz}$ ($Q \approx 10$).
   * Isolates characteristic arcing noise while completely rejecting $50\text{ Hz}/60\text{ Hz}$ power-line ripple and inverter electromagnetic interference (EMI).

3. **Stage 3: Precision Super-Diode Envelope Extraction**
   * Implements an active super-diode rectifier with feedback-enclosed rectification to eliminate diode-drop voltage loss ($V_f \approx 0\text{V}$).
   * Uses a dual time-constant RC network to generate a smooth positive DC envelope ($V_{\text{ENVELOPE}}$) while tracking ambient background noise ($V_{\text{NOISE}}$).

4. **Stage 4: Adaptive Schmitt Trigger Comparator Logic**
   * Employs a high-speed comparator (`LT1016`) with positive feedback hysteresis ($R_{\text{HYST}}$) to eliminate chatter.
   * Features a floating reference voltage tied to the noise floor for dynamic threshold adaptation.

5. **Stage 5: Optocoupler Galvanic Isolation**
   * Integrates optocoupler stages (`PC817`) to establish complete electrical separation between the high-voltage sensing domain and low-voltage digital microcontrollers or protection relays.

---

## 📊 Performance & Simulation Results
* **Detection Latency:** $< 10\,\mu\text{s}$ transient response time.
* **Noise Immunity:** Complete rejection of low-frequency grid ripple and steady-state switching noise.
* **Output:** Clean, rail-to-rail digital trip execution.

---

## 🛠️ Components & Tools
* **Simulation Software:** LTspice
* **Active Devices:** 
  * `LT1057` — Precision Dual JFET Operational Amplifiers
  * `LT1016` — Ultra-Fast High-Speed Comparator
  * `BAT54` / `1N4148` — Fast Switching Diodes
  * `PC817` — Phototransistor Optocouplers

---

## 🚀 Getting Started in LTspice
1. Clone or download this repository.
2. Open `simulation/arc_fault_detector.asc` in LTspice.
3. Run the transient analysis (`.tran 0 20ms 0 10ns`).
4. Probe nodes `VSENSE`, `VBP`, `VENVELOPE`, and `TRIP_OUT` to observe signal conditioning and fault triggering.

---
