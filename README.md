# Artemis-Class Lunar South Pole Mission Suite

![Systems CI](https://github.com/ilex-dallascollege-travis/lunar-mca-digital-twin/actions/workflows/ci.yml/badge.svg) ![Thermal CI](https://github.com/ilex-dallascollege-travis/lunar-night-thermal-sim/actions/workflows/ci.yml/badge.svg) ![TRN CI](https://github.com/ilex-dallascollege-travis/lunar-trn-hazard-sim/actions/workflows/ci.yml/badge.svg)

An integrated Systems Engineering, Flight Software, Thermal, and GNC architecture for a Lunar South Pole crater exploration lander, built to NASA Preliminary Design Review (PDR) standards.

## Subsystem Architecture
| Subsystem | Repository | Core Deliverable | Key Verified Metric |
| :--- | :--- | :--- | :--- |
| **Systems & FSW** | [`lunar-mca-digital-twin`](./lunar-mca-digital-twin) | Parametric sizing (Python) & ConOps FSM (C++17) | 200.11 kg wet mass (30% margin), +20.45 dB X-band, `SAFE_MODE` load shed |
| **Thermal & Power** | [`lunar-night-thermal-sim`](./lunar-night-thermal-sim) | 336-hour transient lunar night survival model | -20.01 C min temp (>= -40 C req), 4,962.67 Wh battery remaining |
| **GNC & Vision** | [`lunar-trn-hazard-sim`](./lunar-trn-hazard-sim) | Terrain-Relative Navigation (TRN) hazard avoidance | 10.77 m divert to 2.86 deg flat zone (1.44 m/s delta-v) |

## Verification Visuals
### 1. Mission Sizing & PDR Margins
![Mission Sizing](assets/sizing_chart.png)

### 2. 336-Hour Lunar Night Thermal & Battery Survival
![Lunar Night Thermal](assets/lunar_night_thermal.png)

### 3. Terrain-Relative Navigation (TRN) Hazard Map & Divert
![TRN Hazard Map](assets/trn_hazard_map.png)

## Quick Start
    git clone --recursive https://github.com/ilex-dallascollege-travis/lunar-mca-mission-suite.git
    python -m pytest lunar-mca-digital-twin/tests/ lunar-night-thermal-sim/tests/ lunar-trn-hazard-sim/tests/
