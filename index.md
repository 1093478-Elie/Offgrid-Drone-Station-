
---
Title: Dual-Axis Solar Tracker for an Off-Grid Drone Station
---

# Home

### Team Members:
* Abdullah Alhebshi ID: 1094916
* Mohammad Awab ID: 1094731
* Yunes Hussein ID: 1089060
* Elie Farah ID: 1093478

## Project Overview

This project is a scaled prototype of the solar backup supply for our Capstone 1 off-grid drone station. A dual-axis solar tracker follows the brightest light and charges a 2S lithium-ion battery. Four light-dependent resistors (LDRs) in a shaded sensor head show which side of the panels gets more light. An Arduino UNO moves two SG90 servos, one for azimuth and one for elevation, until the light is balanced. Two 6 V, 2 W panels (4 W in total) feed a TP5100 charger, and an XL4015 converter supplies the 5 V rail for the electronics. The tracker is compared with the same panels held at a fixed tilt.

## Research Question

Does a dual-axis LDR solar tracker deliver more net energy to a 2S lithium-ion battery than the same panels held at a fixed tilt, once the energy used by its servos is taken into account?

## Project Status

| Work package | Status | Evidence |
|---|---|---|
| Background research and problem framing | Done | [Background Research](#background-research) |
| Measurable requirements and baseline | Done | [Updated Specifications](#updated-specifications) |
| Concept comparison and selection | Done (Concept B, 88/100) | [Concept Selection](#concept-selection) |
| Preliminary calculations (solar gain, energy budget, actuator check) | Done (draft, to be checked by team) | [Engineering Calculations](#engineering-calculations) |
| Risk register and safety plan | Done | [Safety register (summary)](#safety-register-summary) |
| System architecture (power and control) | Done | [System Design](#system-design) |
| Tracker CAD (3D model) | Done | [Solar Tracker Design](#solar-tracker-design) |
| Bill of materials and budget | Done (AED 550 planned, AED 250 reserve; receipts to be added) | [Design and Manufacturing](#design--manufacturing) |
| Manufacture custom parts | Done (3D-printed base, column, gimbal and brackets) | [Design and Manufacturing](#design--manufacturing) |
| Electronics build and first feedback-loop demo | Done (tracking and voltage reading demonstrated) | [Arduino Code](#arduino-code) |
| Full integration and baseline test | In progress (solar charging and simultaneous operation not yet verified) | [Testing and Experimental Validation](#testing-and-experimental-validation) |
| Validation (10 trials per condition) | Not completed (no energy records yet) | [Testing and Experimental Validation](#testing-and-experimental-validation) |

**Overall: 10 of 12 work packages done, 1 in progress, 1 not completed.** The tracker moves on both axes and the battery voltage reading agrees with a multimeter. The tracker-versus-fixed energy comparison and the solar charging check are still open.

## Background Research 

### YouTube Video 1

[Watch Video 1](https://www.youtube.com/watch?v=aHpVVMpBAfo)

### YouTube Video 2

[Watch Video 2](https://www.youtube.com/watch?v=MIAp5ZZ82mk&t=3s)

### Website Resource

[Dual Axis Solar Tracker System With Battery Charging](https://simplecircuitslol.blogspot.com/2025/11/dual-axis-solar-tracker-system-with.html)

## Technical Sources

- Mousazadeh et al. (2009), A review of principle and sun-tracking methods for maximizing solar systems output, Renewable and Sustainable Energy Reviews 13. Source for why and how trackers gain energy.
- Lee et al. (2009), Sun Tracking Systems: A Review, Sensors 9. Source for sensor-based and time-based tracking controllers.
- Meinel and Meinel, Applied Solar Energy: An Introduction. Source for the clear-sky direct-beam relation.
- Kasten and Young (1989), Revised optical air mass tables and approximation formula, Applied Optics 28. Source for the air-mass formula.
- NOAA Global Monitoring Laboratory, NOAA Solar Calculator. Source for the sun-position equations.
- TP5100 data sheet (NanJing Top Power ASIC Corp.). Source for the charger input range and charging stages.

## Updated Specifications

Prototype objectives (O1 to O5):

| ID | Requirement | Target |
|---|---|---|
| O1 | Tracking range | Azimuth 5 to 175 degrees, elevation 1 to 160 degrees |
| O2 | Settling time | 20 s or less for a 45 degree move from the light |
| O3 | Power gain vs fixed panel | Power gain against a fixed panel; numerical threshold not specified |
| O4 | Battery reading accuracy | Within 0.05 V of a multimeter |
| O5 | Cost | AED 800 or less |

The team design record adds ten more requirements (scaled down from the capstone design):

| ID | Requirement | Target | How it is verified |
|---|---|---|---|
| R1 | Daily energy supplied to the loads (electronics plus one drone-battery top-up) | at least 15 Wh/day | Logged energy at the load |
| R2 | Energy gain of tracker vs the same panels locked at 35 degrees | at least +20% Wh/day (reported even if not met) | 10 trials per condition, mean and standard deviation |
| R3 | Pointing error of the tracker | at most 5 degrees (about 0.4% cosine loss) | Logged LDR error and reference sun angle |
| R4 | Tracker motion energy | at most 3% of energy generated | Logged servo current |
| R5 | Battery autonomy with no sun at 80% depth of discharge | at least 1 day | Discharge test at the design load |
| R6 | Battery temperature while charging | at most 45 degrees C, with a cutoff | Temperature log and cutoff check |
| R7 | Actuator torque with safety factor 2 | tilt axis at least 0.19 N·m, azimuth axis at least 0.37 N·m | Servo selection against the actuator check in Engineering Calculations |
| R8 | Size | footprint within 240 x 200 mm base, height about 250 mm | CAD and measurement |
| R9 | Total budget | at most AED 800 | Final BOM |
| R10 | Electrical safety | 2S lithium-ion pack (7.4 V nominal, 8.4 V maximum) with protection circuit and fuse, emergency disconnect in under 1 s | Safety checklist |

The 35 degree control in R2 is a separate benchmark from the 23 degree fixed-panel hypothesis in the report and the 25 degree clear-sky model used in the calculations.

## Concept Selection

All four concepts use the same 4 W solar array and 2S battery pack. They were compared on the number of tracking axes, drive type, build effort, cost and safety.

| Concept | Description |
|---|---|
| A | Single-axis LDR tracker: two LDRs and one SG90 follow the sun east to west at a fixed tilt |
| B | Dual-axis LDR tracker: four LDRs around a cross-shaped divider and two SG90 servos |
| C | Dual-axis tracker with stepper motors and drivers |
| D | Fixed-tilt panel (23 degrees) with no sensors or moving parts |

Ratings run from 1 (poor) to 5 (excellent). The weighted score is rating x weight / 5, so the best possible total is 100.

| Criterion | Weight | Concept A | Concept B | Concept C | Concept D |
|---|---|---|---|---|---|
| Tracking performance | 20% | 3 (12) | 5 (20) | 5 (20) | 1 (4) |
| Feasible 7-week build | 25% | 5 (25) | 4 (20) | 3 (15) | 5 (25) |
| Feedback control and measurement | 20% | 3 (12) | 5 (20) | 4 (16) | 1 (4) |
| Budget and part availability | 15% | 5 (15) | 4 (12) | 3 (9) | 5 (15) |
| Safety and reliability | 20% | 5 (20) | 4 (16) | 3 (12) | 5 (20) |
| **Total weighted score** | 100% | 84 / 100 | **88 / 100** | 72 / 100 | 68 / 100 |
| **Rank** | | 2nd | **1st** | 3rd | 4th |

**Selected: Concept B.** It scores 88/100, four points ahead of Concept A. It gives a feedback loop on each axis and can be built with small position servos. Concept C also covers both axes, but its drivers and extra current are a drawback for a 4 W panel pair. Concept D is kept as the fixed control for the energy comparison.

## System Design
<img width="1127" height="740" alt="12aa58ae-4c10-4d4c-8165-4be6244fbec2" src="https://github.com/user-attachments/assets/ab68b49b-a6e2-4f0c-9406-19529d804254" />

### Subsystems

| Subsystem | Component | Notes |
|---|---|---|
| Generation | 2 solar panels, 6 V, 2 W each, connected in series | 4 W in total, mounted in a tilting tray |
| Motion | 2 SG90 servos: azimuth (D2) and elevation (D13) | Both start at 90 degrees; firmware limits 5 to 175 and 1 to 160 degrees |
| Sensing | 4 LDRs, each with a 10 kΩ resistor, in a cross-shaped sensor head | Read on A0 to A3 |
| Control | ELEGOO UNO R3 | Standalone tracking; serial output and commands optional |
| Storage | 2 x 18650 cells in series (2S) | 7.4 V nominal, 8.4 V full |
| Power distribution | XL4015 buck converter set to about 5 V | Supplies the UNO, servos and relay module |
| Charging | TP5100 charger and relay (bench demonstration only) | Solar charging not yet verified |
| Battery monitoring | 20 kΩ / 10 kΩ divider on A4 | A4 reads one third of the pack voltage |

### Power and signal paths

- **Solar generation:** panel 1 + panel 2 in series, then relay contact, then TP5100 input, then the 2S battery pack.
- **Power distribution:** battery, then isolation switch and fuse, then XL4015 input, then the regulated 5 V rail for the Arduino, LDR dividers, two servos and the relay module.
- **Battery monitoring:** pack positive, then the 20 kΩ / 10 kΩ divider, then Arduino A4, with pack negative tied to Arduino GND.

### Control design

Every 150 ms the firmware reads the four LDRs and smooths them with an exponential filter (constant 0.15). It then calculates a horizontal error, (TL + BL) / 2 - (TR + BR) / 2, and a vertical error, (TL + TR) / 2 - (BL + BR) / 2. A servo moves only when its error is above 60 ADC counts and has pointed the same way for 3 readings in a row. Each step is 1 degree, or 2 degrees if the error is 180 counts or more. The tracker holds position when the average light is below 80 counts. This is an incremental controller, not a PID controller, because the SG90s are position servos.

## Solar Tracker Design

[Download Solar Tracker AutoCAD File (.DWG)](Solar%20Tracker%20PD.dwg)

The printed parts are the base plate, central support column, dual-axis gimbal and the mounting brackets. The CAD views of the sensor divider, servo mounting bracket and tilt mechanism are in Presentation 2 and in the report.

## Arduino Code

The complete firmware, with the pin map, settings, serial commands and upload steps, is in the [README](README.md). The sketch is also saved as [firmware/solar_tracker.ino](firmware/solar_tracker.ino).

## Engineering Calculations

Three calculations were carried out.

### 1. Power gain from tracking

The direct sunlight on a panel is proportional to the cosine of the angle between the sun's rays and the panel's normal. A dual-axis tracker keeps that angle close to zero. The model uses the NOAA sun-position equations, the Meinel clear-sky relation for direct normal irradiance and the Kasten and Young air-mass formula. The fixed panel faces south at 25 degrees in the model. The model is clear-sky and direct-beam only.

| | Fixed panel | Tracking |
|---|---|---|
| Direct sunlight on the panel per day (kWh/m²) | 5.14 | 7.03 |

Predicted gain = (7.03 - 5.14) / 5.14 = **36.8%** more direct sunlight with tracking. This is a prediction for sunlight on the panel, not a measured gain at the battery.

### 2. Efficiency and daily energy budget

| Quantity | Fixed panel | Tracking |
|---|---|---|
| Panel output at rating (Wh/day) | 20.5 | 28.1 |
| After derating factor 0.80 (Wh/day) | 16.4 | 22.5 |
| Into battery, charger efficiency 0.85 (Wh/day) | 14.0 | 19.1 |
| Servo idle allowance, 2 x 10 mA at 5 V, 24 h (Wh/day) | none | -2.8 |
| Battery energy after servo allowance (Wh/day) | 14.0 | 16.3 |

The derating factor, charger and buck efficiencies and servo idle current are model assumptions. After the servo allowance the modeled advantage is about 2.3 Wh/day. The estimate leaves out the current used while the servos move.

The pack stores a nominal 7.4 V x 3.0 Ah = 22.2 Wh. At 80% depth of discharge, 17.76 Wh is usable, which gives an ideal 1.18 days at a 15 Wh/day load (before converter and battery losses).

### 3. Actuator check

The early design set torque targets of 0.19 N·m (tilt) and 0.37 N·m (azimuth), including a safety factor of two. The manufacturer lists 1.8 kgf·cm stall torque for the analog SG90 at 4.8 V, which is 0.177 N·m. A direct-drive SG90 at that rating does not reach either target, so the installed servo and the load on it need to be confirmed.

## Design Optimization

Problems found while building, and the changes made:

| # | Problem observed | Change made | Result |
|---|---|---|---|
| 1 | Servo movement caused jitter and unstable battery readings | Exponential filter (0.15) on the LDRs; battery voltage averaged over 20 samples, first sample after switching channels discarded | Steadier readings reported (no numerical before/after record) |
| 2 | Panel hunting: small back-and-forth movements near the target | 60-count deadband and 3-reading direction confirmation | Hunting reduced; panel settles |
| 3 | Battery voltage reading inaccurate with the default 5.0 V ADC reference | ADC reference calibrated to 5.081 V | 7.522 V on the Arduino against 7.510 V on the multimeter (pack); 3.765 V against 3.760 V (one cell) |
| 4 | Relay logic could switch charging on for an unprotected pack | Relay held OFF at start-up; relay commands limited to manual bench tests; charging contacts disconnected | Relay defaults to OFF |
| 5 | Servo direction depended on how the servos were mounted | Direction constants added (H_DIRECTION, V_DIRECTION = -1) | Panel turns toward the light on both axes |

## Design & Manufacturing

The base plate, central support column, dual-axis gimbal and mounting brackets were 3D printed. The cross in the sensor head casts a shadow across the four LDRs when the tray points away from the light, and it moves with the tray.

### Bill of materials and budget

| Budget item | AED |
|---|---|
| Two 6 V, 2 W panels | 80 |
| Two SG90 servos | 80 |
| Cells, holder, charger, protection | 100 |
| Print and laser-cut materials | 80 |
| UNO, LCD, light, current and temperature sensors | 150 |
| Converter, fuse, switch, wiring | 60 |
| **Parts and fabrication** | **550** |
| Reserve | 250 |
| **Budget cap** | **800** |

Receipts have not been added yet, so the final cost is still to be confirmed.

### Arduino connections

| Pin | Function |
|---|---|
| A0 to A3 | LDR dividers: A0 bottom-left, A1 bottom-right, A2 top-left, A3 top-right |
| A4 | Battery pack divider (20 kΩ upper, 10 kΩ lower); 8.4 V on the pack gives about 2.8 V on A4 |
| D2 | Azimuth (horizontal) servo |
| D13 | Elevation (vertical) servo |
| D7 | Relay module input (active-low, bench demonstration only) |
| 5 V, GND | XL4015 rail supplies the UNO, servos and relay module; signal and measurement circuits share ground |

## Testing and Experimental Validation

### Planned energy comparison

Ten runs with tracking and ten runs with the same panels fixed. For each pair, record the tilt, start time, run length, lighting and starting battery charge, and alternate which setup goes first. Energy is measured at the battery terminals so that current going straight to a servo is not counted as charging. Voltage and net current are logged together, and each sample gives power P = V x I, which is added up over the run. The mean and standard deviation of the ten energies are then compared.

### Results so far

| Check | Result |
|---|---|
| LDRs respond to light and shade | Checked |
| Servo movement on both axes, with jitter reduction | Checked |
| Battery voltage reading vs multimeter | 7.522 V against 7.510 V (pack), a difference of 0.012 V, within the 0.05 V target (O4) |
| Relay COM-NO switching | Checked with a continuity meter |
| XL4015 output | Adjusted to about 4.98 to 5.00 V with no load |
| Solar charging and simultaneous operation | Not verified |
| Tracking vs fixed energy comparison (10 + 10 trials) | No energy records yet |

### Safety register (summary)

| Hazard | Main control |
|---|---|
| Battery fire or overheating | Charging contacts kept disconnected until a protection board is fitted; charge only while supervised |
| Short circuit | Fuse on battery positive; insulated connections; wiring check before each power-up |
| Over-voltage on the Arduino input | 20 kΩ / 10 kΩ divider, at most 2.8 V on A4 |
| Supply conflict | Arduino powered only from the XL4015 5 V rail; no USB and external 5 V together |
| 5 V rail drop | XL4015 sized for about 2 A; output set to 4.98 to 5.00 V |
| Over-voltage at charger input | Measure the panels' open-circuit voltage in direct sun before connecting the charger |
| No emergency stop | ON/OFF switch on the XL4015 positive input; OFF command stops tracking |
| Pinch points | Hands clear while tracking; software angle limits |
| Heat in direct sun | Shade the battery and electronics; monitor temperature |
| Tip-over or wind damage | Weighted base; test only in low wind |

The full register is in the final report.

## Presentation 1

Presentation slides link: [Presentation 1 (PPTX)](presentations/Presentation_1.pptx)

Video Link: To be updated.

## Presentation 2

Presentation slides link: [Presentation 2 (PPTX)](presentations/Presentation_2.pptx)

Video Link: To be updated.

## Bibliography

1. Mousazadeh, H., Keyhani, A., Javadi, A., Mobli, H., Abrinia, K., and Sharifi, A. (2009). A review of principle and sun-tracking methods for maximizing solar systems output. *Renewable and Sustainable Energy Reviews*, 13(8), 1800-1818. https://doi.org/10.1016/j.rser.2009.01.022
2. Meinel, A. B., and Meinel, M. P. (1976). *Applied Solar Energy: An Introduction*. Addison-Wesley.
3. Kasten, F., and Young, A. T. (1989). Revised optical air mass tables and approximation formula. *Applied Optics*, 28(22), 4735-4738.
4. NOAA Global Monitoring Laboratory. NOAA Solar Calculator. https://gml.noaa.gov/grad/solcalc/
5. Tower Pro. SG90 Analog servo, manufacturer's specifications.
6. Lee, C.-Y., Chou, P.-C., Chiang, C.-M., and Lin, C.-F. (2009). Sun Tracking Systems: A Review. *Sensors*, 9(5), 3875-3890.
7. NanJing Top Power ASIC Corp. TP5100 (Rev. 2.4) data sheet.
8. Video 1, Video 2 and the dual-axis tracker blog post listed under Background Research.

