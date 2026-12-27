EV Battery Management System (BMS)

Project Description

This project focuses on designing and simulating a basic Lithium-Ion Battery Management System (BMS) for Electric Vehicles using MATLAB and Simulink. The system monitors important battery parameters, estimates battery condition, and detects abnormal operating conditions to improve battery safety and performance.

Key Features

1. Battery Voltage Monitoring

Monitors battery voltage continuously and checks whether it is within the safe operating range.

2. Current Monitoring

Measures battery charging and discharging current to identify excessive current conditions.

3. Temperature Monitoring

Monitors battery temperature and detects overheating conditions.

4. State of Charge (SOC) Estimation

Estimates the remaining battery charge using the Coulomb Counting method. It indicates the available battery capacity as a percentage.

5. State of Health (SOH) Calculation

Calculates battery health by comparing present battery capacity with its rated capacity.

6. Battery Protection System

Uses threshold-based protection to detect:

- Overvoltage
- Undervoltage
- Overcurrent
- Overtemperature

The protection logic combines fault signals and generates a fault status.

7. Cell Imbalance Detection

Monitors the voltage of individual battery cells and identifies cells whose voltage exceeds the selected threshold. It generates a balancing status command.

Software Used

- MATLAB
- Simulink

Project Outcome

The project demonstrates a basic BMS simulation that monitors battery parameters, estimates SOC and SOH, detects abnormal conditions, and identifies cell voltage imbalance.

Future Scope

1. Advanced SOC Estimation

The Extended Kalman Filter (EKF) can be implemented to improve SOC estimation accuracy.

2. Thermal Management

A detailed thermal model and cooling system can be added to control battery temperature.

3. Actual Cell Balancing Circuit

Passive or active cell balancing circuits can be developed to maintain equal voltage levels across battery cells.

4. Advanced Battery Model

A detailed Lithium-Ion battery equivalent circuit model can be added to study battery charging and discharging behaviour.
## Project Images

### Complete Simulink Model
![Complete Model](Complete_Model.png)

### Battery Dashboard
![Dashboard](Dashboard.png)

### Cell Imbalance
![Cell Imbalance](Cell_Imbalance.png)

### Fault Detection
![Fault Detection](Fault_Detection.png)

### SOC Graph
![SOC Graph](SOC_Graph.png)
