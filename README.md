# 5V / 10A Synchronous Buck Converter — TPS51397ARJER

A compact, high-efficiency **4-layer PCB** design for a 5V, 10A synchronous step-down (buck) converter based on the Texas Instruments **TPS51397ARJER** IC.

---

## Overview

This project implements a high-current, fixed 5V output power supply suitable for embedded systems, SBCs, and industrial load applications. The design leverages the TPS51397A's integrated MOSFETs, D-CAP3™ adaptive on-time control, and ULQ™ (Ultra Low Quiescent) operation for high efficiency across the full load range.

---

## Electrical Specifications

| Parameter              | Value                        |
|------------------------|------------------------------|
| Input Voltage (Vin)    | 4.5V – 24V                   |
| Output Voltage (Vout)  | 5V (fixed via resistor divider) |
| Maximum Output Current | 10A                          |
| Switching Frequency    | 500 kHz / 800 kHz (MODE pin) |
| Feedback Reference     | 0.6V                         |
| Soft-Start Time        | ~1.2 ms (internal) / configurable via CSS pin |
| Package                | 20-VQFN HotRod™ (3.0 × 3.0 mm) |
| Operating Temp (Tj)    | –40°C to +125°C              |

---

## Key IC Features (TPS51397ARJER)

- **Integrated synchronous MOSFETs** — no external FETs required
- **D-CAP3™ control** — fast transient response, internal compensation; stable with ceramic capacitors
- **ULQ™ mode** — ultra-low quiescent current for battery-powered applications
- **Eco-mode™ / Out-of-Audio™ (OOA)** — selectable via MODE pin for light-load efficiency or audio-friendly switching
- **Power-Good indicator** — open-drain `PG` pin, asserted low on fault
- **Protections**: OVP, UVP, OCP, OTP, UVLO
- **Output discharge function** — active pulldown on output when disabled

---

## PCB Design Details

| Property           | Detail                          |
|--------------------|----------------------------------|
| Layer Count        | 4 layers                         |
| EDA Tool           | KiCad (files in `5V_10A_Buck/`) |
| Layer Stackup      | Signal / GND / Power / Signal    |
| Input Capacitors   | X5R/X7R, ≥35V rating, ~44µF recommended |
| Output Capacitors  | Low-ESR ceramic (X5R/X7R)       |

### Layer Strategy
- **Layer 1 (Top):** Component placement, signal routing
- **Layer 2:** Solid GND plane — minimizes switching noise, provides return path
- **Layer 3:** Power plane / high-current routing
- **Layer 4 (Bottom):** Secondary signal routing, thermal vias

### Layout Highlights
- AGND and PGND separated and connected at a single point under the IC
- Short, wide traces on SW node to minimize parasitic inductance
- Bootstrap capacitor (BST) placed as close as possible to BST and SW pins
- Input decoupling capacitors placed directly at VIN pin
- Thermal vias under the exposed pad for heat dissipation

---

## Repository Structure

```
5V_10A-Buck-converter/
├── 5V_10A_Buck/        # KiCad schematic and PCB layout files
├── Files/              # Gerber files, BOM, fabrication outputs
└── README.md
```

---

## Getting Started

### Fabrication
1. Open Gerber files from the `Files/` folder in your preferred Gerber viewer (e.g., KiCad GerbView, Altium, or online tools like PCBWay viewer).
2. Submit to your PCB fab with the following specs:
   - **Layers:** 4
   - **Copper weight:** ≥ 2 oz on inner layers recommended for 10A capability
   - **Surface finish:** HASL or ENIG

### Editing the Design
1. Open `5V_10A_Buck/` in **KiCad**.
2. Schematic: `*.kicad_sch`
3. PCB layout: `*.kicad_pcb`

### Output Voltage Adjustment
Vout is set by a resistor divider on the FB pin:

$$V_{OUT} = 0.6V \times \left(1 + \frac{R_1}{R_2}\right)$$

For 5V output: R1 = 110kΩ, R2 = 15kΩ (or nearest E96 values).

---

## Protection Features

| Protection | Behavior |
|------------|----------|
| OVP (Over Voltage) | PG pulled low, converter latches off |
| UVP (Under Voltage) | PG pulled low |
| OCP (Over Current) | Low-side FET held on, pulse suppressed until current drops |
| OTP (Over Temp) | Thermal shutdown, auto-restart |
| UVLO | Shuts down below minimum Vin threshold |

---

## References

- [TPS51397A Datasheet (Texas Instruments)](https://www.ti.com/lit/ds/symlink/tps51397a.pdf)
- [TPS51397A Product Page](https://www.ti.com/product/TPS51397A/part-details/TPS51397ARJER)

---

## Author

**Amar Gangadhar A **  
Electronics Engineer | Embedded Systems Designer |   Embedded Firmware Developer


