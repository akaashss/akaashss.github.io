---
title: " Motor Cooling System Design"
excerpt: "Designed a Simscape-based liquid cooling system for an FSEV, managing 10 kW peak thermal loads while achieving 22% power savings through dynamic pump and fan control."
collection: projects
date: 2025-02-01
sitemap: false
order: 7
---

## 1. Project Context

The project was carried out by a team of five for Kriti'25, the project focused on developing a liquid cooling system for a Formula Student Electric Vehicle (FSEV) equipped with an EMRAX 208 motor and a BAMOCAR-D3 motor controller. With peak heat dissipation reaching 10 kW, the objective was to maintain component temperatures below 45°C under dynamic driving conditions while minimizing cooling system power consumption.

## 2. My Contributions

My work primarily focused on the cooling circuit layout and its control strategy.

- **Cooling System Layout:** Designed the basic single-loop liquid cooling architecture.
- **Control Strategy:** Developed the complete control system in MATLAB/Simscape, including lookup-table-based pump flow regulation based on motor temperature and PID-based fan speed control.
- **System Simulation:** Implemented the control logic using Simscape and evaluated its performance under varying thermal loads.

*Note: Radiator sizing was outside the scope of my individual contributions.*

## 3. System Architecture and Control

The cooling system used a single-loop liquid circuit to transfer heat from the motor and controller to the radiator.

The control strategy combined two approaches:

- **Pump Control:** A temperature-dependent lookup table regulated coolant flow based on motor temperature.
- **Fan Control:** A PID controller dynamically adjusted fan speed to respond to temperature variations and maintain thermal stability.

This approach allowed the cooling system to adapt to changing thermal loads without continuously operating the pump and fan at maximum speed.

## 4. Simulation and Results

The system was modeled and evaluated using MATLAB/Simscape under representative driving conditions.

- Maintained motor temperature within the specified 45°C limit during the simulated drive cycle.
- Achieved up to **22% power savings** compared with constant-speed cooling operation.
- Demonstrated the effectiveness of temperature-based pump and fan control in reducing cooling system energy consumption.

## 5. Implementation

The complete cooling system and control architecture were modeled in Simscape.

<img width="927" height="287" alt="Simulink_Model" src="https://github.com/user-attachments/assets/2bd1d241-862d-46c7-bdc1-0b3e81a3715b" />
