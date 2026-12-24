# Sub-10 µs Analog DC Arc Fault Detector for 800 V EV/BESS 
---

## Overview

Series DC arc faults on 800 V electric-vehicle (EV) and battery energy storage system (BESS) buses do not have current zero-crossings to self-extinguish. This project presents an all-analog DC arc fault detection chain simulated in **LTspice** to target sub-10 µs latency without ADC sampling or DSP overhead.

### Signal Chain
1. **800 V Bus & Arc Generator:** Behavioural series-arc model inserting a 20 V step and broadband white noise at `t = 2 ms`.
2. **Current Sensing & AC Coupling:** `1 mΩ` shunt (`R_SHUNT`) AC-coupled via `C_AC = 10 nF` into `R1 = 1 kΩ` (`fc ≈ 16 kHz`).
3. **Active Bandpass Filter:** Multiple-feedback (MFB) topology around `LT1363` (`±15 V` supplies) targeting ~74 kHz.
4. **Envelope Detector:** `1N5819` Schottky diode with `C_ENV = 1 nF` and `R_ENV = 10 kΩ` (`τ = 10 µs`).
5. **Ultra-Fast Comparator:** `LT1016` (`5 V` supply) with a `2.5 V` reference generating `TRIP_SIGNAL`.

---

## Schematic & Waveforms

> Place the four image files in `assets/` (or adjust the relative paths below to match your repo layout; check the `.jpeg` vs `.jep` extension on `Bus_voltage_arc_node_op`).

| Stage / View | Preview |
| :--- | :--- |
| **HVDC / Arc Detector Schematic** | ![HDVC Circuit](HDVC_ckt.jpeg) |
| **Bus Voltage at Arc Node (`V(n007)`)** | ![Bus Voltage Arc Node Output](Bus_voltage_arc_node_op.jpeg) |
| **Bandpass Filter Output (`V(n004)`)** | ![Bandpass Filter Output](Bandpass_filter_output.jpeg) |
| **Envelope Detector Output (`V(n013)`)** | ![Envelope Detector Output](Envelope_detector_output.jpeg) |

---

## Simulation Setup (LTspice)

- **Analysis Directive:** `.tran 0 5m 0 100n` (5 ms duration, 100 ns max step)
- **Switch Model:** `.model SW_ARC SW(Ron=0.001 Roff=10Meg Vt=0.5)`
- **Arc Behavioural Source:** `V = (time > 2 ms) · (20 + 5 · white(10^6 · time))`
- **Bus / Load:** `V1 = 800 V` (`Rser = 0.05 Ω`), `R_LOAD = 80 Ω`, `V3 = PULSE(1 0 2m 1µ 1µ 10m)`

### Key Component Parameters

| Stage | Component | Value / Parameters |
| :--- | :--- | :--- |
| Bus source | `V1` | 800 V, series resistance `0.05 Ω` |
| Load | `R_LOAD` | `80 Ω` |
| Arc switch | `SW_ARC` | `Ron = 1 mΩ`, `Roff = 10 MΩ`, `Vt = 0.5 V` |
| Switch control | `V3` | `PULSE(1 0 2m 1µ 1µ 10m)` |
| Arc source | `B1` (behavioural) | `V = (time > 2 ms) · (20 + 5 · white(10^6 · time))` |
| Current sensing | `R_SHUNT` | `1 mΩ` |
| AC coupling | `C_AC` | `10 nF` (`fc ≈ 16 kHz` with `R1`) |
| Bandpass filter | `LT1363` (`±15 V`) | `R1 = R2 = 1 kΩ`, `R3 = 10 kΩ`, `C2 = C3 = 680 pF` |
| Envelope detector | `1N5819` | `C_ENV = 1 nF`, `R_ENV = 10 kΩ` (`τ = 10 µs`) |
| Comparator | `LT1016` (`5 V`, `V4`) | Reference `V2 = 2.5 V` |

---

## Results & Margin Analysis

| Node | Before Arc (`< 2 ms`) | After Arc (`> 2 ms`) | Observation |
| :--- | :--- | :--- | :--- |
| Bus `V(n007)` | `≈ 799 V` | `≈ 780 V`, `±3 V` noise | Arc voltage step and noise reproduced |
| BPF `V(n004)` | `≈ 6 mV` | `≈ 6 mV ± 0.4 mV`, `8 mV` spike | Ignition transient & in-band noise present, low amplitude |
| Envelope `V(n013)` | `≈ 222.7 mV` | `≈ 222.7 mV` | No trip response |
| Comparator ref | `2.5 V` | `2.5 V` | Threshold not crossed |

### Why It Does Not Trip Yet
- **Low shunt sensitivity:** `1 mΩ` yields only sub-millivolt in-band noise after the filter.
- **Missing post-filter gain:** No high-gain stage between the MFB bandpass output and rectifier.
- **Schottky dead zone:** `1N5819` forward drop suppresses the `±0.4 mV` signal; the `~222.7 mV` reading reflects DC bias/offset rather than arc energy.
- **Filter tuning note:** Schematic values evaluate closer to ~105 kHz (`Q ≈ 2.2`) rather than the 74 kHz target.

---

## Next Steps / Future Scope

- Replace or augment the `1 mΩ` shunt with a higher-sensitivity sensor or isolated CT / Rogowski coil.
- Add post-filter gain (tens of dB) and replace passive diode rectification with an active precision rectifier.
- Re-tune `C2`, `C3`, and resistors for the target passband and re-verify `τ` vs. trip latency against `< 10 µs`.
- Test immunity against inverter switching and load transients; optionally pair with a digital supervisor (FFT/wavelet/ML).

---

## References

1. UL 1699B — Photovoltaic (PV) DC Arc-Fault Circuit Protection.
2. IEC 63027 — Photovoltaic power systems: DC arc detection and interruption.
3. NFPA 70 (NEC) — Article 690.11.
4. Analog Devices / Linear Technology — LT1363 and LT1016 datasheets.
5. Diodes Inc. / ON Semiconductor — 1N5819 datasheet.
