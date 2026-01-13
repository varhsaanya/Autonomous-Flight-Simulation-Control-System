## Autonomous Flight Simulation & Control System README

6-DOF RC aircraft dynamics model built in MATLAB/Simulink for stability analysis, controller validation, and mission planning. Interfaces with FlightGear for real-time visualization.

## Project Overview

Developed to support SAE AeroDesign competition aircraft design. Models full flight dynamics including aerodynamic forces, control surface response, and environmental effects. Used for pre-build validation of stability, landing performance, and control tuning.

## Key Capabilities

- **6-DOF Dynamics**: Nine state variables (velocities, angular rates, Euler angles) with geodetic position updates (lat/lon/alt).
- **Airframe Parameters**: Configurable mass, mean aerodynamic chord (MAC), wing area, CG location.
- **Real-Time Visualization**: Direct FlightGear integration for 3D flight path and attitude display.
- **Analysis Tools**: Parameter sweeps for configuration trade-offs; landing trajectory optimization.

## Technical Implementation

**Core Model**:

State Vector: [u, v, w, p, q, r, φ, θ, ψ]
Position: [lat, lon, alt] (geodetic)
Inputs: Control surface deflections + throttle

- Body-to-NED frame transformations
- Wind tunnel data validation (<5% error on lift/drag)
- Modular controller interface for PID/P&O tuning

**Validation Results**:
- Stable flight demonstrated across tested CG positions and loading conditions
- Consistent safe landings with <10m overshoot on touchdown zone

## Tech Stack

- MATLAB R2023a+
- Simulink Aerospace Blockset
- FlightGear 2020.3+
- Python (optional post-processing)
