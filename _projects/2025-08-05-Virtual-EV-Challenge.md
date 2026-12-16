---
title: "Autonomous Energy Management and Charging Decisions for Electric Vehicles"
excerpt: "Developed EV energy optimization and charging algorithms, integrating vehicle simulations, battery management, and EV–charging station communication."
collection: projects
sitemap: false
order: 2
---
## 1. Project Context

A team of five participated in the **Virtual EV Challenge**, sponsored by Bosch and IPG Automotive India. The challenge involved developing energy management and autonomous charging strategies for an electric vehicle operating on a simulated Bangalore–Pune highway route using IPG CarMaker.

The project progressed through three phases, covering vehicle energy optimization, autonomous charging decisions and multi-agent coordination for limited charging infrastructure.

## 2. My Contributions

My primary contribution was the development of the vehicle's supervisory control strategy during Phases 1 and 2, using MATLAB/Simulink.

### Phase 1 – Vehicle Energy Management

Developed the supervisory control strategy from scratch to optimize vehicle speed and motor torque under battery and powertrain constraints.

- **Velocity Optimization:** Developed control logic to adjust target velocity based on battery current and State of Charge (SoC).
- **Torque Control:** Implemented a closed-loop torque calculation strategy based on target and actual vehicle velocity.
- **FMU Integration:** Exported the Simulink model as a Functional Mock-up Unit (FMU) and integrated it with IPG CarMaker for simulation.

<img width="2922" height="1492" alt="model" src="https://github.com/user-attachments/assets/f9b03071-7ad5-406e-a403-f17b46095542" />


### Phase 2 – Autonomous Charging Decisions

Contributed to the control strategy and system architecture for autonomous charging.

- **Charging Decisions:** Developed vehicle-side control logic to identify charging requirements and select appropriate charging stations based on travel time and battery SoC objectives.
- **System Architecture:** Contributed to the design of the multi-agent architecture comprising a Car Agent, Station Agent, and Communication Bridge.
- **Vehicle State Management:** Implemented supervisory control logic for route following, parking, charging, and rejoining the route.

<img width="1920" height="1080" alt="Screenshot (169)" src="https://github.com/user-attachments/assets/6c2b8d9b-c316-4624-b33b-0e5ebfabfd80" />


### Phase 3 – Multi-Agent Charging Coordination

Contributed to the initial system architecture and AI-agent development for coordinating multiple EVs competing for limited charging station availability. This phase involved exploring agent-based coordination and charging resource allocation.

## 3. Tools and Technologies

- MATLAB / Simulink
- IPG CarMaker
- Functional Mock-up Interface (FMI/FMU)
- Python
- Docker
- KUKSA DataBroker
- Fetch.ai uAgents

## 4. Project Scope

The project covered vehicle-level energy optimization, autonomous charging decisions and multi-agent coordination across three progressive challenge phases. My primary implementation work was in the supervisory control strategies developed during Phases 1 and 2.

