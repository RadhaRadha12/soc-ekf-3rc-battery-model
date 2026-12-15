# 3-RC Battery Model with EKF SOC and Core-Temperature Estimation

Final-year B.Tech project (Group 5, Dept. of Electrical & Electronics Engineering, JSS Academy of Technical Education, Noida, 2026).
**Team:** Madhav Agrawal, Prankushi Singh, Sahil Shyam Gupta, Satyam Rai · **Guide:** Dr. Anand Kumar Pandey

A MATLAB/Simulink simulation of a Li-ion cell for battery management work. A 3-RC equivalent-circuit model is the "virtual battery". An Extended Kalman Filter (EKF) estimates state of charge (SOC), and a two-node thermal model extends it to estimate the hidden core temperature.

## Why

A BMS can't measure SOC or the cell's core temperature directly. It only sees current, terminal voltage and surface temperature. Coulomb counting drifts, and surface sensors lag behind the core. A model-based observer fixes both.

## How it works

1. **Input profile:** drive cycles (US06 / FUDS) or constant-current pulses.
2. **3-RC plant model:** `Vt = OCV(SOC) − I·R0 − V1 − V2 − V3`. The three RC branches capture fast, medium and slow voltage dynamics.
3. **State-space model:** state vector `x = [SOC, V1, V2, V3]ᵀ`, discretised for simulation.
4. **EKF observer:** predict, then correct using the voltage error. The OCV-SOC curve is linearised with a Jacobian at each step. Q and R set how much the model and the sensor are trusted.
5. **Electro-thermal extension:** joule heating `I²·R0` at the core node, core-to-surface and surface-to-ambient heat flow. The augmented state is `[SOC, V1, V2, V3, Tc]ᵀ`, corrected using the measured surface temperature.
6. **Temperature-dependent parameters:** 2-D lookup tables scale R0–R3 with temperature.
7. **DCIR check:** 10 s discharge pulses at 1C/2C to compare the model's ohmic and polarisation resistance.

## Simulink models

3-RC plant:

![3-RC plant](docs/img/simulink-3rc-plant.png)

Electro-thermal battery dynamics with temperature lookup tables:

![Electro-thermal model](docs/img/simulink-electrothermal-battery-dynamics.jpg)

## What I learned

- Where an RC model stops being accurate, and how the starting SOC guess and the Q/R tuning affect how fast the EKF converges.
- Why core temperature matters for safety, and how a thermal model lets a BMS estimate it from surface readings.

## Files

<!-- TODO: add the MATLAB scripts (.m) and Simulink models (.slx) -->
MATLAB scripts and Simulink models: to be added.

## References

- G. L. Plett, *Battery Management Systems*, Vol. I & II, Artech House, 2015.
- G. L. Plett, "Extended Kalman filtering for battery management systems of LiPB-based HEV battery packs," *J. Power Sources*, 2004.
- H. He, R. Xiong, J. Fan, "Evaluation of lithium-ion battery equivalent circuit models for SOC estimation," *Energies*, 2011.
- M. Chen, G. A. Rincón-Mora, "Accurate electrical battery model capable of predicting runtime and I-V performance," *IEEE Trans. Energy Conversion*, 2006.
