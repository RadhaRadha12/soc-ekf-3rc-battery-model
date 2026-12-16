# Battery Modelling for SOC Estimation

Final-year B.Tech group project (Group 5, Dept. of Electrical & Electronics Engineering, JSS Academy of Technical Education, Noida, 2025–2026).
**Team:** Madhav Agrawal, Prankushi Singh, Sahil Shyam Gupta, Satyam Rai · **Guide:** Dr. Anand Kumar Pandey

We studied how a battery management system (BMS) estimates a Li-ion cell's state of charge (SOC), and started building a Simulink cell model to test those methods on.

## Status

**Work in progress, not a finished model.** We built Simulink battery-dynamics blocks aimed at an electro-thermal 3-RC equivalent-circuit model, but the full model was not completed. Kalman-filter (EKF) SOC estimation was studied, not implemented. There are no validated accuracy figures.

## What we studied

- **Equivalent-circuit models:** a series resistance R0 plus RC branches. The terminal voltage is `Vt = OCV(SOC) − I·R0 − ΣVk`, and each RC branch adds one time constant of voltage recovery.
- **Coulomb counting:** `SOC(t) = SOC0 − (1/Qn)∫I dt`. It is simple, but it drifts with current-sensor offset and needs a correct starting SOC.
- **Kalman filtering (EKF):** use the cell model to predict the voltage, then correct SOC from the voltage error. We studied it as the way to fix coulomb-counting drift.
- **Where each falls short in a real BMS:** sensor offset, temperature effects, ageing and parameter identification.

## What we built

- Simulink battery-dynamics blocks: an OCV–SOC lookup and temperature-dependent parameter tables, toward an electro-thermal 3-RC model.
- Worked with the NASA PCoE Li-ion battery dataset (18650 cells cycled to end of life).

3-RC plant structure in Simulink (in progress):

![3-RC plant](docs/img/simulink-3rc-plant.png)

Battery-dynamics blocks with temperature lookup tables (in progress):

![Battery dynamics](docs/img/simulink-electrothermal-battery-dynamics.jpg)

## Next steps

1. Fit R0 and one or two RC pairs from pulse data and check the terminal-voltage fit.
2. Add coulomb counting, then an EKF, and compare their SOC error.
3. Add the thermal part once the electrical model matches the data.

## References

- G. L. Plett, *Battery Management Systems*, Vol. I & II, Artech House, 2015.
- G. L. Plett, "Extended Kalman filtering for battery management systems of LiPB-based HEV battery packs," *J. Power Sources*, 2004.
- H. He, R. Xiong, J. Fan, "Evaluation of lithium-ion battery equivalent circuit models for SOC estimation," *Energies*, 2011.
- B. Saha, K. Goebel, "Battery Data Set," NASA Prognostics Data Repository, NASA Ames Research Center.
