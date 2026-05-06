# airbreathing_engine_ODP

## Description
Continuation of https://github.com/mr0sg/airbreathing_engine_DP
The characteristic curves of the compressor and turbines are obtained, and the performance of the engine is studied throughout a range of altitudes for any operating conditions.

## Objective
Characterization of the performance of the engine for its operation at off design conditions:
- Characteristic curves of compressors
- Characteristic curves of turbines
- Performance maps of the engine

## Features
- Propeller sizing: C_P vs J (pitch angle and propeller efficiency as parameters)
- Scaling of performance maps of turbomachinery from design point:
  - Low pressure compressor scaling: π_LP vs mdot_LP (shaft speed as parameter)
  - Low pressure compressor scaling: eta_LP vs mdot_LP (shaft speed as parameter)
  - High pressure compressor scaling: π_HP vs mdot_HP (shaft speed as parameter)
  - High pressure compressor scaling: eta_LP vs mdot_LP (shaft speed as parameter)
  - Low pressure turbine scaling: π_LP vs mdot_LP (shaft speed as parameter)
  - Low pressure turbine scaling: eta_LP vs mdot_LP (shaft speed as parameter)
  - High pressure turbine scaling: π_HP vs mdot_HP (shaft speed as parameter)
  - High pressure turbine scaling: eta_LP vs mdot_LP (shaft speed as parameter)
- TSFC vs E @h_cruise (flight speed and fuel consumption as parameters)
- TSFC vs E @0.6h_cruise (flight speed and fuel consumption as parameters)
- TSFC vs E @h_SL (flight speed and fuel consumption as parameters)
- TSFC vs E @h_cruise (flight speed shaft speed as parameters)
- TSFC vs E @0.6h_cruise (flight speed and shaft speed as parameters)
- TSFC vs E @h_SL (flight speed and shaft speed as parameters)

## Tech Stack
- Language: MATLAB
- Toolboxes: Optimization Toolbox, Aerospace Toolbox

## Usage
Run the corresponding `OutputX_Y.m` scripts. Extract everything inside the same folder before running.
