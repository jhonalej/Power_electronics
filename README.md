# Electric Vehicle Traction Drive System Design  
**EE467 – Power Electronics**

## Overview

This project presents the analytical design, simulation, and thermal evaluation of a complete electric vehicle (EV) traction drive system. The system integrates a high-voltage battery, a bi-directional DC/DC boost converter, a three-phase voltage source inverter (VSI), and a permanent magnet motor modeled as an equivalent RL load.

The objectives of this project were to:

- Determine the duty cycle range of the DC/DC boost converter  
- Size the minimum required inductance under ripple constraints  
- Derive inverter modulation indices for multiple operating conditions  
- Extract equivalent RL motor parameters  
- Perform IGBT power loss calculations using datasheet characteristics  
- Design and validate a heatsink using thermal resistance modeling  

The system was evaluated under three representative EV operating conditions.

---

## System Architecture

### Battery
- Input voltage range: 300–500 V  
- Supports regenerative braking (bi-directional power flow)

### DC/DC Boost Converter
- Regulated output voltage: 600 V DC  
- Switching frequency: 10 kHz  
- Continuous conduction mode (CCM)  
- Inductor designed based on ripple constraints  

### Three-Phase Inverter
- Sinusoidal-Triangular PWM (SPWM)  
- Switching frequency: 5 kHz  
- DC bus voltage: 600 V  
- Drives equivalent RL motor model  

### Thermal Conditions
- Coolant / ambient temperature: 25°C  

---

## Boost Converter Design

### Duty Cycle Range

The boost converter relation:

Vout = Vin / (1 - D)

For the specified battery range:

- At 300 V → D = 0.5  
- At 500 V → D = 0.1667  

Operating duty cycle range:

0.1667 ≤ D ≤ 0.5

---

### Inductor Sizing

Design constraint:
- Maximum peak-to-peak ripple current: 100 A  
- Switching frequency: 10 kHz  

Using ripple current analysis:

Ipp = (Vout(1 − D)D Ts) / L  

Worst-case design yields:

Lmin = 150 µH  

This ensures ripple current remains within limits across the full input voltage range.

---

## Inverter Modulation Analysis

Output power relation:

P = 3 · Vph,RMS · IRMS · pf  

Modulation index:

ma = (2√2 · Vd) / Vdc  

### Operating Conditions

| Operating Mode | Power | Frequency | Modulation Index |
|---------------|--------|-----------|------------------|
| Max Power / Max Torque | 75 kW | 400 Hz | 0.9207 |
| High Speed / Low Torque | 50 kW | 800 Hz | 0.8184 |
| Low Speed / High Torque | 25 kW | 40 Hz | 0.1964 |

All operating points remain within the linear SPWM region.

---

## Equivalent Motor Modeling

The motor was modeled as an RL load derived analytically at each operating condition.

Impedance:

Z = Et / I  

Resistance:

R = Z · pf  

Inductance:

L = XL / (2πf)  

### Derived Inductances

| Condition | Frequency | Inductance |
|------------|-----------|------------|
| Max Power / Max Torque | 400 Hz | 285 µH |
| High Speed / Low Torque | 800 Hz | 173 µH |
| Low Speed / High Torque | 40 Hz | 398 µH |

These parameters were implemented in inverter simulations.

---

## Inverter Simulation

The inverter was implemented using:

- Six-switch three-phase bridge topology  
- Sinusoidal reference signals  
- Triangular carrier comparison  
- Logic-based PWM generation  

For each operating condition:
- Modulation index adjusted  
- Frequency updated  
- Corresponding RL parameters applied  

Simulation confirmed:
- Balanced three-phase output  
- Proper PWM waveform generation  
- Frequency scaling across modes  
- Current response consistent with RL modeling  

---

## IGBT Power Loss Analysis

Device selected: Mitsubishi CM600DY-24A  

Evaluated at:
- 75 kW output power  
- 300 V input  
- 250 A DC current  

### Loss Breakdown

Conduction Loss:
Pcond = 206.25 W  

Switching Loss:
Psw = 750 W  

Diode Loss:
Pdiode = 370 W  

### Total Module Loss

Ptotal = 1326.25 W  

This value was used for thermal design.

---

## Thermal Design

Using junction-to-case, case-to-sink, and sink-to-ambient thermal resistances:

IGBT Junction Temperature:
Tj_IGBT = 84.03°C  

Diode Junction Temperature:
Tj_diode = 74.46°C  

Both remain within safe operating limits at 25°C ambient.

The heatsink design satisfies steady-state thermal requirements under worst-case operation.

---

## Technical Outcomes

- Complete EV traction drive architecture designed analytically  
- Boost converter validated under ripple constraints  
- Inverter modulation limits verified  
- Motor equivalent RL parameters derived and simulated  
- Semiconductor losses quantified using datasheet curves  
- Thermal stability validated through resistance network modeling  

---

## Skills Demonstrated

- Power electronics converter design  
- SPWM inverter analysis  
- Semiconductor loss modeling  
- Thermal resistance network analysis  
- Three-phase system simulation  
- EV traction system integration  

---