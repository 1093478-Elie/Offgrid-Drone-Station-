
---
Title: Off-Grid Solar Power System for Desert Environments
---

# Home

### Team Members:
* Abdullah Alhebshi ID: 1094916
* Mohammad Awab ID: 1094731
* Yunes Hussein ID: 1089060
* Elie Farah ID: 1093478

## Project Overview

This project is a scaled prototype of the solar backup supply for our Capstone 1 off-grid drone station. A dual-axis solar tracker follows the brightest light and charges a 2S lithium-ion battery. Four light-dependent resistors (LDRs) in a shaded sensor head show which side of the panels gets more light. An Arduino UNO moves two SG90 servos, one for azimuth and one for elevation, until the light is balanced. Two 6 V, 2 W panels (4 W in total) feed a TP5100 charger, and an XL4015 converter supplies the 5 V rail for the electronics. The tracker is compared with the same panels held at a fixed tilt.

### Abstract

This project compares a dual-axis solar tracker with a fixed panel for a small drone-station backup supply. Four light sensors guide two servos, and two 2 W panels feed a charger for a 7.4 V battery. The dual-axis servo design scored 88/100 in the team’s concept comparison. A clear-sky model at 25° fixed tilt predicts 36.8% more incident direct sunlight with tracking. In a separate bench check, the controller read 7.522 V against 7.510 V on a multimeter, within the ±0.05 V target at that point. The model and the voltage check do not establish an energy gain at the battery. The ten tracking and ten fixed-panel energy records remain unavailable.

### Introduction

The Capstone 1 drone hub needs backup power if the grid or generator goes offline. This project focuses on the solar tracker that charges the backup battery. As the sun moves, a fixed panel receives its direct beam at a changing angle. Moving the panel can collect more sunlight, but also draws energy from the system. The comparison therefore uses net energy delivered to the battery.

**Objective.** The aim is to compare a dual-axis tracker with the same panels at fixed tilt and to check the motion, charging and cost targets for a scaled prototype.

**Scope.** The prototype uses low-voltage DC. The one-day autonomy target applies to the scaled design. The full-size hub has a separate 36-hour backup target. Testing covers charging a battery or supplying a dummy load. The instructor approved the change of project topic.

### Team Roles

| Name | Role |
|---|---|
| Abdullah Alhebshi | Contributed to the design, building and testing of the solar tracker prototype and to writing the report. |
| Mohammad Awab | Contributed to the design, building and testing of the solar tracker prototype and to writing the report. |
| Yunes Hussein | Contributed to the design, building and testing of the solar tracker prototype and to writing the report. |
| Elie Farah | Contributed to the design, building and testing of the solar tracker prototype and to writing the report. |

### AI Tool Use

| AI tool | AI use log |
|---|---|
| ChatGPT | Arduino code and design on SolidWorks |
| Claude | Ensure everything in the document makes sense and is correct |

## Research Question

Does a dual-axis LDR solar tracker deliver more net energy to a 2S lithium-ion battery than the same panels held at a fixed tilt, once the energy used by its servos is taken into account?

## Project Status

| Work package | Status | Evidence |
|---|---|---|
| Background research and problem framing | Done | [Background Research](#background-research) |
| Measurable requirements and baseline | Done | [Updated Specifications](#updated-specifications) |
| Concept comparison and selection | Done (Concept B, 88/100) | [Concept Selection](#concept-selection) |
| Preliminary calculations (solar gain, energy budget, actuator check) | Done (draft, to be checked by team) | [Engineering Calculations](#engineering-calculations) |
| Risk register and safety plan | Done | [Safety register (summary)](#safety-risk-register) |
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

### Background and Literature

At noon a fixed panel may face the Sun almost squarely. A few hours later the Sun has moved, so the same panel catches the beam at an angle. How much does that matter? If the beam intensity stays the same, the direct irradiance on the panel varies with cos θ. Here θ is measured from a line perpendicular to the panel. At 60°, cos θ is 0.5, so the panel receives half the direct irradiance it would receive head-on. A tracker can reduce that loss by turning the panel during the day (Mousazadeh et al., 2009).

Our single-axis concept follows the Sun from east to west. Its tilt stays fixed. The dual-axis mount can also tilt the tray as the Sun rises or sets. The number of axes tells us which movements are possible. A separate choice is how to decide when to move. On our mount, a divider casts a shadow across four light-dependent resistors (LDRs). Comparing the left and right readings tells the controller which way to turn. The top and bottom pair guides the tilt. A time-based controller instead calculates the expected direction of the Sun from the location, date and time (Lee et al., 2009).

The battery label gives a nominal voltage of 7.4 V. Its charging limit comes from the two cells in series. Each cell is rated for 4.2 V at full charge, giving 2 × 4.2 V = 8.4 V for the pack. During normal charging the TP5100 first holds the current steady while the voltage rises. Reaching 8.4 V changes what the charger controls. It now holds the pack at that voltage while the current tapers down to the termination threshold. A voltmeter showing 8.4 V on its own therefore cannot tell us whether charging has finished. Since the TP5100 is a buck charger, the panel voltage under load must also give it enough headroom and stay within its input rating (NanJing Top Power ASIC Corp., n.d.).

**Hypothesis.** With the same panels, charger, lighting, and starting battery state of charge, the dual-axis LDR tracker will deliver more energy (Wh) to the 2S battery over the same test period than the panels held at a fixed 23° tilt.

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

The team design record adds ten requirements (R1–R10), including a 20% daily energy gain against a 35° control. The Testing and Experimental Validation section distinguishes this benchmark from the 23° fixed-panel hypothesis and the 25° clear-sky model.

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

### System overview

Four LDRs are used within the prototype to analyze the amount of light falling on each side of the sensor head. The ELEGOO UNO R3 microcontroller controls two SG90 servos to move a solar panel mount both horizontally and vertically. Two 18650 lithium ion batteries (each 3.7V and 3000mAh) produce a nominal 7.4V power source. The buck converter, model XL4015, produces a stable 5V supply since the Arduino requires max 5V. Further to this, a TP5100 battery charger and Arduino-manipulated relay constitute the solar panel charging circuit. In regards to the Arduino (microcontroller), it analyzes the overall battery voltage using a resistor divider. The two 6 V, 2 W solar panels are connected in series, providing 12 V nominal and 4 W in total. The system has three power and signal paths:

### Mechanical design

A 2-axis pan-tilt system is used. The azimuth servo (D2) allows the platform to revolve around a vertical axis so that it can track the sun from east to west. The elevation servo (D13) then inclines/declines the panel to match the sun angle. Both servos are initially set at 90 degrees. To ensure the system does not become damaged, the firmware restricts their range of movement to between 5-175 degrees (azimuth) and 1-160 degrees (elevation).

There are four LDRs, which are split by a cross member inside a sensor head. This is then secured to the platform so that the sensors rotate along with the platform. If the platform is not facing the light source then the cross-member blocks one or both LDRs. The controller utilizes the variation in the LDR values as its error signal. For this design, we just used the 3D printer to print the base plate, central support column, dual-axis gimbal mechanism, and the mechanical mounting brackets.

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

Tracking uses a feedback loop. The Arduino measures the four LDRs and moves each servo to reduce the error on its axis. The table below identifies the command, feedback and output.

| Element | Implementation |
|---|---|
| Set point | Equal light on all four LDRs (error = 0) |
| Sensors (feedback) | 4 LDRs, each in a voltage divider with a 10 kΩ resistor, on pins A0–A3 |
| Controller | ELEGOO UNO R3 running the tracking firmware |
| Actuators | 2 SG90 servos: azimuth on D2, elevation on D13 |
| Controlled output | Panel azimuth and elevation angles |
| Logged every 1 s | Command: servo angles H and V Feedback: the four LDR readings Performance: battery pack voltage |

Every 150 ms the firmware measures the four LDRs and smooths each reading with an exponential filter, x̂k = x̂k−1 + α (xk − x̂k−1), with α = 0.15. It then calculates a horizontal and a vertical error:

```
e_H = (TL + BL)/2 - (TR + BR)/2      (horizontal error)
e_V = (TL + TR)/2 - (BL + BR)/2      (vertical error)
```

where TL, TR, BL and BR are the filtered top-left, top-right, bottom-left and bottom-right readings in ADC counts (0 to 1023).

The controller used here is not a PID controller but rather an incremental controller. As mentioned before, the SG90s are position servos. So, in the firmware, each servo is moved stepwise towards the brighter side until the error is within a dead band.

- Dead band: no movement while |error| is 60 counts or less.
- Confirmation: the error must point the same way for 3 readings in a row before the servo moves.
- Step size: 1 degree per step, or 2 degrees when |error| is 180 counts or more.

The tracker holds position if average light falls below 80 counts. Controller settings and the decision flow are recorded in Appendices B and C.

If the controller takes a step after each group of three 150 ms samples, the interval is 0.45 s. Steps of 1° or 2° give a nominal command rate of 2.2–4.4°/s. A command rate alone does not establish a measured settling time.

Serial commands allow manual control during testing. ON and OFF start and stop tracking, CENTER returns both servos to 90°, H <angle> and V <angle> lock the panel at a chosen angle (used for the fixed-panel baseline), and STATUS prints the current readings. The relay commands R ON and R OFF are for isolated bench testing only; the firmware never enables charging automatically.

## Solar Tracker Design

[Download Solar Tracker AutoCAD File (.DWG)](Solar%20Tracker%20PD.dwg)

The printed parts are the base plate, central support column, dual-axis gimbal and the mounting brackets. The CAD views of the sensor divider, servo mounting bracket and tilt mechanism are in Presentation 2 and in the report.

### Arduino Code

The complete firmware, with the pin map, settings, serial commands and upload steps, is in the [README](README.md). The sketch is also saved as [firmware/solar_tracker.ino](firmware/solar_tracker.ino).

## Engineering Calculations

Three analyses were carried out: the expected power gain from tracking, the torque needed from the elevation servo, and the efficiency and daily energy budget of the system.

### 1. Power gain from tracking

A panel’s output is proportional to the direct sunlight falling on it, which drops with the cosine of the incidence angle θ between the sun’s rays and the panel’s normal:

```
G_panel = G_DNI x cos(theta)                                        (1)
```

For a panel tilted at angle β and facing south (azimuth 180°), the incidence angle is:

```
cos(theta) = cos(z) x cos(beta) + sin(z) x sin(beta) x cos(gamma_s - 180)    (2)
```

where z is the sun’s zenith angle (90° − elevation) and γs is the sun’s azimuth. A dual-axis tracker keeps θ ≈ 0, so cos θ ≈ 1. Assumptions:

- The team model is labeled Abu Dhabi, 27 November. The underlying minute-by-minute solar-position record was unavailable for independent reproduction.
- Sun position uses the NOAA solar position equations.
- Direct normal irradiance uses the Meinel clear-sky relation, with air mass from Kasten and Young.
- The fixed panel faces south at 25 degrees in this model. Clear sky and direct beam only. The model angle differs from the 23 degree report hypothesis and the 35 degree design benchmark.

The hourly model values are given in Appendix A. The chart shows the team’s direct-beam estimate for each hour.

The predicted daily gain from tracking is:

```
Gain = (H_track - H_fixed) / H_fixed = (7.03 - 5.14) / 5.14 = 36.8%         (3)
```

At 08:00 the fixed surface receives 231/530 ≈ 44% of the tracker’s direct irradiance. At noon the fraction rises to 790/852 ≈ 93%. The calculated daily gain of 36.8% refers to direct sunlight on the panel at the modeled tilt. Net energy delivered to the battery depends on losses, sky conditions and power drawn by the tracker [1].

### 2. Efficiency and daily energy budget

The calculation follows energy from the panels to the battery. The equations use modeled daily irradiation H, panel area A and rated power. The hourly inputs appear in Appendix A.

```
eta_panel = P_rated / (G_STC x A)                                   (4)
E_batt = P_rated x (H / G_STC) x k x eta_ch                         (5)
```

The inputs are a 4 W panel pair and standard irradiance of 1,000 W/m². H is the modeled daily irradiation. The team budget assumes a derating factor of 0.80, charger efficiency of 0.85, buck efficiency of 0.85 and 10 mA idle current per servo on the 5 V rail. These values are model assumptions. The servo allowance covers 24 hours of idle current and omits movement peaks.

| Quantity | Fixed panel | Tracking |
|---|---|---|
| Sunlight on panel, H (Wh/m²) | 5,137 | 7,027 |
| Solar energy on panel area, H × A (Wh) | 153.7 | 210.3 |
| Panel output at rating, Prated · H / GSTC (Wh) | 20.5 | 28.1 |
| After derating, k = 0.80 (Wh) | 16.4 | 22.5 |
| Into battery, ηch = 0.85 (Wh) | 14.0 | 19.1 |
| Servo use, 2 × 10 mA × 5 V ÷ 0.85 × 24 h (Wh) | – | −2.8 |
| Battery energy after servo idle allowance, before common loads (Wh/day) | 14.0 | 16.3 |
| Modeled panel-to-battery conversion (assumed area) | 9.1% | 9.1% |

Using the 0.030 m² panel area assumed in this model, rated efficiency is about 4/ (1,000 × 0.030) = 13.3%. The earlier CAD envelope gives 2 × 0.173 × 0.099 = 0.0343 m² for both modules, including their edges. The energy comparison uses the same 4 W rating in both cases.

Before servo use, the modeled battery input rises from about 14.0 to 19.1 Wh/day. The allowance for powered servos is 2 × 0.010 A × 5 V × 24 h / 0.85 = 2.82 Wh/day. The difference after that allowance is about 2.3 Wh/day. This comparison assumes the fixed mount draws no servo current. The fixed test must record whether its servos remain powered. The estimates exclude moving-servo current and common controller consumption. Turning off servo power overnight could reduce the idle loss, subject to the mount holding its position.

The pack stores a nominal 7.4 V × 3.0 Ah = 22.2 Wh. At 80% depth of discharge, the nominal usable energy is 17.76 Wh. With a 15 Wh/day load, ideal autonomy would be 17.76/15 = 1.18 days before converter and battery losses. If the common controller draws the assumed 50 mA from the 5 V rail for 24 hours, its modeled battery use is 5 × 0.050 × 24/0.85 = 7.06 Wh/day. It matters for absolute runtime even though the same load appears in both setups.

The 15 Wh/day load target gives another check on the size of the array. At the combined 4 W rating the panels would need 15 Wh ÷ 4 W = 3.75 equivalent full-power hours per day, even before the charger and tracker use any energy.

### 3. Actuator check

Actuator sizing. The early design set torque targets of 0.19 N·m for tilt and 0.37 N·m for azimuth, both including a safety factor of two [8]. Tower Pro lists 1.8 kgf·cm stall torque for its analog SG90 at 4.8 V [5]. Converting gives 1.8 × 9.80665 × 0.01 = 0.177 N·m. Even at stall, a direct drive with that rating falls short on both axes. The installed variant, gearing and working torque need confirmation. A stronger actuator or a reduction drive would need a fresh travel and speed check.

## Design Optimization

In weeks 3–4 the group filtered the LDRs and averaged the pack readings to reduce jitter. A 60-count dead band and three-reading confirmation reduced hunting. In weeks 4–5 they calibrated the ADC reference to 5.081 V, bringing the pack reading within 0.012 V of the multimeter. The relay was then held off at startup for isolated bench tests. Direction constants were added in weeks 5–6 after the first mount moved away from the light. Appendix E gives the team’s record; measured before-and-after jitter and settling times were unavailable.

Problems found while building, and the changes made:

| # | Problem observed | Change made | Result |
|---|---|---|---|
| 1 | Servo movement caused jitter and unstable battery readings | Exponential filter (0.15) on the LDRs; battery voltage averaged over 20 samples, first sample after switching channels discarded | Steadier readings reported (no numerical before/after record) |
| 2 | Panel hunting: small back-and-forth movements near the target | 60-count deadband and 3-reading direction confirmation | Hunting reduced; panel settles |
| 3 | Battery voltage reading inaccurate with the default 5.0 V ADC reference | ADC reference calibrated to 5.081 V | 7.522 V on the Arduino against 7.510 V on the multimeter (pack); 3.765 V against 3.760 V (one cell) |
| 4 | Relay logic could switch charging on for an unprotected pack | Relay held OFF at start-up; relay commands limited to manual bench tests; charging contacts disconnected | Relay defaults to OFF |
| 5 | Servo direction depended on how the servos were mounted | Direction constants added (H_DIRECTION, V_DIRECTION = -1) | Panel turns toward the light on both axes |

## Design & Manufacturing

The team’s assembly photos show the sensor divider, servo bracket, tilt joint and assembled tracker in the System Design section. The group reports printing the base plate, central support column, gimbal and mounting brackets. The cross on the sensor head casts a shadow across the four LDRs when the tray points away from the light. It moves with the tray, so the light difference changes as the servos turn.

The earlier CAD used a 140 mm turntable, 122 mm yoke arms, a 185 × 218 mm tray and an 8 mm pivot. These are drawing dimensions for the earlier enclosure concept [8]. The photographed assembly needs its own measurements for comparison. In both designs, the joint has to move freely at its limits without catching the wires or crushing them under the tray.

The two 6 V panels are connected in series for a nominal 12 V at the charger input. The TP5100 is a buck charger; the loaded input must stay above pack voltage with enough headroom for regulation. The chip data sheet gives 5–12 V as the operating range and 18 V as the absolute maximum [7]. The panel open-circuit voltage in sun and the selected module’s rating still need numerical records. The absolute maximum is not a design operating voltage.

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

The team set aside AED 800. The listed parts and fabrication account for AED 550 of that amount, leaving AED 250 in reserve. The final cost can be checked once the receipts are available.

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

### Experimental method

The comparison calls for ten runs with tracking and ten with the same panels fixed at 23°. Record the actual tilt, start time, run length, lighting and initial battery charge for each pair. Reverse the order in alternate pairs. A trial at 23° tests the report hypothesis. Testing the separate 20% daily-gain target requires comparable full-day records at 35°. The 25° model is a third, separate comparison.

Measure at the battery terminals for both setups. A sensor placed at the charger could count current that goes straight to a servo as if it had charged the battery. Before a run, compare the voltage reading with a multimeter and zero the current sensor with the load disconnected. Log voltage and net current together. The record also needs the instrument model, its uncertainty, the time between readings and any loads powered separately.

Each sample gives one power value, P = VI. For two readings taken a minute apart, for example, their average power in watts is multiplied by 1/60 hour to obtain the energy for that minute. Use the actual spacing between samples and add the intervals for the whole run. If current leaves the pack to drive the mount, that interval counts against the net energy gained.

### Results

The Arduino measurements were higher than the multimeter readings at both test voltages. For the pack, the difference was 7.522 V − 7.510 V = 0.012 V. For one cell it was 3.765 V − 3.760 V = 0.005 V. Both values are within our 0.05 V target. To calculate how much energy goes into the pack, we also need the current flowing into it over the run.

No energy log was supplied for either set of ten trials. The predicted irradiance curve in the Engineering Calculations section and the measured voltage check above address different questions. For the energy test, calculate the mean as ΣEᵢ/10 and the sample SD as √[Σ(Eᵢ − mean)²/9], both in Wh. If the fixed mean is positive, percentage gain is 100 × (tracking mean − fixed mean)/fixed mean. A per-pair energy plot and a plot of the two means with ±1 SD require those readings.

**Prototype requirements and verification findings**

| ID | Criterion | Finding |
|---|---|---|
| O1 | Azimuth 5–175°; elevation 1–160° | Limits set in firmware; actual travel unverified. |
| O2 | Settle in ≤20 s after 45° step | Unverified. No timed trace. |
| O3 | Power gain against fixed panel | Threshold unspecified; paired power unknown. |
| O4 | Within ±0.05 V of meter | Met at pack check (+0.012 V). |
| O5 | Final cost ≤AED 800 | Planned cost within cap; actual spend unverified. |
| R1 | Supply ≥15 Wh/day to loads | Unverified. No daily load-energy record. |
| R2 | ≥20% daily gain vs 35° fixed | Unverified. Model uses 25°. |
| R3 | Pointing error ≤5° | Unverified. No reference-angle readings. |
| R4 | Motion energy ≤3% of generated energy | Unverified. Drive energy not logged. |
| R5 | ≥1 day at 80% depth of discharge | 1.18 days ideal; no discharge test. |
| R6 | Charge ≤45 °C with cutoff | Temperature check recorded; cutoff unverified. |
| R7 | Tilt ≥0.19 N·m; azimuth ≥0.37 N·m | Not met by direct-drive SG90 at published 4.8 V rating. |
| R8 | Base ≤240 × 200 mm; height about 250 mm | Earlier CAD base meets target. Final dimensions unverified. |
| R9 | Cost ≤AED 800 | AED 550 planned, AED 250 reserve; receipts unavailable. |
| R10 | 2S pack ≤8.4 V, fuse, protection; disconnect <1 s | Protection and switch reported. Full-system isolation time and 8.4 V termination unverified. |

Four safety checks. The team reports the protection board fitted, relay contacts isolated and rail checked under load. Polarity, fuse rating and charger termination lack recorded values. For mechanical safety, software limits are set; a clearance and pinch-point inspection across the full travel is still needed. The switch was tested on the XL4015 branch; isolation of every source in under one second remains unverified. For outdoor use, temperature and stability checks were reported, but no cutoff temperature, wind speed or trip record accompanies them.

**Quick checks recorded**

| Check | Result |
|---|---|
| LDRs respond to light and shade | Checked |
| Servo movement on both axes, with jitter reduction | Checked |
| Battery voltage reading vs multimeter | 7.522 V against 7.510 V (pack), a difference of 0.012 V, within the 0.05 V target (O4) |
| Relay COM-NO switching | Checked with a continuity meter |
| XL4015 output | Adjusted to about 4.98 to 5.00 V with no load |
| Solar charging and simultaneous operation | Not verified |
| Tracking vs fixed energy comparison (10 + 10 trials) | No energy records yet |

### Safety risk register

**Principal hazards and controls.** The full register is in Appendix D.

| Risk | Control | Recorded evidence |
|---|---|---|
| Battery fire / short circuit (high) | Pack protection, fuse, isolated charging contacts. | Protection and isolated contacts reported. |
| Supply conflict / overvoltage | Single regulated supply, A4 divider, charger input check. | Pack calibration and rail checks recorded. |
| Unexpected motion / trapping | Mechanical clearance, software limits, supply switch. | Switch tested; isolation time unknown. |
| Heat / wind / tip-over | Shade and ventilation, temperature monitoring, low wind. | Checks reported; no cutoff or wind readings. |

### Conclusion

Concept B ranked first, and the pack reading agreed with the multimeter within 0.012 V. The 25° clear-sky model predicts that the moving panels receive more direct sunlight, but the tracker also powers two servos. Its actual advantage at the battery remains unknown until the twenty trial energies are available. The torque check points to an immediate improvement: review the drive rating before relying on the mount under load. Recording servo energy alongside net battery energy would show where the extra sunlight goes.

## Appendices

### Appendix A: Hourly Model Values

The 25 degree fixed-panel model used in the power-gain calculation.

| Time | Sun elevation | Sun azimuth | Incidence on fixed panel | cos θ | Tracking (W/m²) | Fixed (W/m²) |
|---|---|---|---|---|---|---|
| 07:00 | 1.8° | 115.2° | 78.0° | 0.208 | 86 | 18 |
| 08:00 | 13.7° | 122.5° | 64.2° | 0.435 | 530 | 231 |
| 09:00 | 24.5° | 131.8° | 50.8° | 0.632 | 710 | 449 |
| 10:00 | 33.7° | 143.8° | 38.2° | 0.786 | 795 | 626 |
| 11:00 | 40.2° | 159.2° | 27.5° | 0.887 | 838 | 743 |
| 12:00 | 42.9° | 177.5° | 22.1° | 0.927 | 852 | 790 |
| 13:00 | 41.3° | 196.2° | 25.4° | 0.903 | 844 | 762 |
| 14:00 | 35.7° | 212.5° | 35.1° | 0.818 | 810 | 662 |
| 15:00 | 27.1° | 225.4° | 47.4° | 0.677 | 738 | 500 |
| 16:00 | 16.6° | 235.3° | 60.6° | 0.490 | 592 | 290 |
| 17:00 | 5.0° | 243.0° | 74.3° | 0.270 | 238 | 64 |
| Daily total (sunrise to sunset, 1-minute steps) | Daily total (sunrise to sunset, 1-minute steps) | Daily total (sunrise to sunset, 1-minute steps) | Daily total (sunrise to sunset, 1-minute steps) | Daily total (sunrise to sunset, 1-minute steps) | 7.03 kWh/m² | 5.14 kWh/m² |

### Appendix B: Controller Settings

Settings applied in the Arduino code.

| Setting | Value | Purpose |
|---|---|---|
| Loop period | 150 ms | How often the LDRs are read |
| Filter constant α | 0.15 | Smooths noisy LDR readings |
| Deadband | 60 ADC counts | Stops hunting near the target |
| Direction confirmations | 3 readings | Ignores short disturbances |
| Step size | 1° (2° if /error/ ≥ 180) | Balances speed and smoothness |
| Low-light threshold | 80 counts (average) | Stops tracking at night or in heavy shade |
| Angle limits | Azimuth 5–175°, elevation 1–160° | Protects the mechanism |
| Status output | Every 1 s over serial | Data logging |

### Appendix C: Controller Decision Flow

1. Start: centre both servos (90 degrees, 90 degrees), relay OFF, tracking ON.
2. Every 150 ms, read the 4 LDRs and smooth them with the filter (0.15).
3. If the average light is below 80, hold position (no movement).
4. Otherwise calculate the horizontal and vertical errors for each axis.
5. If an error is above 60 for 3 readings in a row (same direction), move that servo 1 degree toward the brighter side (2 degrees if the error is 180 or more), within the angle limits.
6. Otherwise make no movement, and repeat on the next cycle.

The flow chart is in Appendix C of the report.

### Appendix D: Full Safety Register

Team-reported checks and controls.

| # | Hazard | Cause | Risk | Mitigation | Check / status |
|---|---|---|---|---|---|
| 1 | Battery fire or overheating | Overcharge or excessive cell temperature if protection or charger configuration is incorrect | High | Charging contacts kept disconnected; fit a 2S protection board before live charging; charge only while supervised, on a non-flammable surface | Relay COM–NO isolated (done). Protection board (done). |
| 2 | Short circuit | Loose breadboard wires or exposed battery terminals | High | Fuse on battery positive; insulated connections; check wiring before each power-up | Continuity and polarity check. |
| 3 | Over-voltage on Arduino input | Pack positive connected directly to A4 or 5 V | Medium | 20 kΩ / 10 kΩ divider: V(A4) = Vpack/3, max 2.8 V at 8.4 V | Arduino 7.522 V vs multimeter 7.510 V (done) |
| 4 | Supply conflict | USB and external 5 V connected together; misuse of VIN | Medium | Power the Arduino only from the XL4015 5 V rail; VIN not used; never connect USB and external 5 V without isolation | Wiring check (done) |
| 5 | 5 V rail drop (brownout) | Servo start-up and stall current exceed the rail’s capacity | Medium | XL4015 sized for about 2 A; output set to 4.98–5.00 V | Unloaded 5 V measured (done). Under servo load (done) |
| 6 | Over-voltage at charger input | Series panel voltage can exceed the selected board’s operating input range. | Medium | Measure the panels’ open-circuit voltage in direct sun before connecting the charger | ~10 V under flashlight (done). Direct-sun test (done) |
| 7 | No emergency stop | No quick way to cut power if something goes wrong | Medium | ON/OFF switch on the XL4015 positive input cuts all electronics; OFF command stops tracking | Switch installed and disconnect tested (done) |
| 8 | Pinch points | Servo arms and platform move automatically | Low | Keep hands clear while tracking is ON; software angle limits; CENTER/OFF commands | Covered by check 7 |
| 9 | Heat in direct sun | Battery and electronics exposed to UAE sun during outdoor tests | Medium | Shade the battery and electronics; monitor temperature during tests | Temperature check (done) |
| 10 | Tip-over or wind damage | Wind load on the panel; light base | Low | Weighted base. Park panels flat in wind and test only in low wind. Stability margin requires a documented load calculation or test. | Outdoor stability check (done) |

### Appendix E: Full Development Log

Team observations, actions and outcomes.

| # | Date | Problem observed | Evidence | Change made | Result |
|---|---|---|---|---|---|
| 1 | Week 3-4 | Servo-induced jitter and unstable battery readings (A4) after full integration | Team observed serial readings fluctuate as the servos moved. | Exponential filter (α = 0.15) on LDR readings; battery voltage averaged over 20 samples, with the first sample after switching channel discarded | Team reported steadier readings; no numerical before/after record. |
| 2 | Week 4 | Panel hunting: small back-and-forth movements near the target | Observed servo oscillation during tracking | 60-count deadband and 3-reading direction confirmation added | Hunting reduced; panel settles |
| 3 | Week 4-5 | Battery voltage reading inaccurate with the default 5.0 V ADC reference | Comparison against a multimeter | ADC reference calibrated to 5.081 V | 7.522 V vs 7.510 V (pack) and 3.765 V vs 3.760 V (one cell) |
| 4 | Week 5 | Relay logic could switch charging on for an unprotected pack | Charger termination and cell protection not verified | Relay held OFF at start-up; relay commands limited to manual bench tests; charging contacts disconnected | Relay defaults to OFF; contacts isolated for control tests. Charger termination awaits verification. |
| 5 | Week 5-6 | Servo direction depended on how the servos were mounted | Team draft records initial movement away from the light; no independent log. | Direction constants added (H_DIRECTION, V_DIRECTION = −1) | Panel turns toward the light on both axes |

### Appendix F: Additional Design Pictures

The pictures are in Appendix F of the report: components used in the prototype, solar panel and LDR location, a second view of the components (breadboard, Arduino, jumper wires, batteries, step-down converter), the Arduino and 7.4 V lithium-ion batteries, a top view of the prototype showing the LDRs and solar panels, and the relay, push button and step-down converter.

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
