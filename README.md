# Conveyor Control System – CODESYS PLC Project

## Objectives

The objective of this project is to develop a solid foundation in PLC programming, control logic development, fault handling, and HMI visualization.

The project simulates an industrial conveyor system capable of handling normal operating conditions, monitoring production, and detecting conditions. Through development and testing, I aim to understand how PLC logic, sensors, timers, counters, and operator interfaces work together in an industrial automation environment.

The project will also serve as a technical portfolio demonstrating my understanding of industrial control systems and practical troubleshooting.

## Software and Development Environment

| Category | Configuration |
|---|---|
| PLC Software | CODESYS V3.5 SP22 Patch 2 |
| Programming Language | Ladder Diagram (LD) |
| Simulation | CODESYS Control Win V3 x64 |
| Project Type | Conveyor Control System |

## Features

The following features have been implemented in the PLC program:

### 1. Conveyor Startup and Shutdown
- Start and stop control logic.
- Startup sequence using a TON on-delay timer.
- Startup siren indication.
- Controlled shutdown sequence.
- Shutdown siren indication.

### 2. Product Detection and Counting
- Sensor-based product detection.
- CTU counter for tracking individual products.
- Product counter reset functionality.
- Rising-edge counting to prevent continuous counting while a sensor remains active.

### 3. Batch Production Management
- Batch counter using a CTU function block.
- Batch completion detection.
- Batch reset functionality.
- Batch completion indication.

### 4. HMI Visualization (In Development)
- Equipment status indicators.
- Conveyor and motor status monitoring.
- Current batch and completed batch counters.
- Operator control interface.
- Production progress visualization.
- Alarm summary section.

## System Design

The system is organized around a PLC program that processes operator commands and simulated field inputs to control conveyor operation and monitor production.

The main components include:

- **Inputs:** Start/stop commands, emergency stop, safety switch, and product detection sensor.
- **PLC Logic:** Startup/shutdown sequences, timers, counters, production calculations, and future fault-handling logic.
- **Outputs:** Conveyor motor control and status/siren indications.
- **HMI:** Operator controls, equipment status, production information, and alarm notifications.

Additional system diagrams and screenshots will be included as development progresses.

## Screenshots

Screenshots will be added to demonstrate the development and operation of the project.

Planned documentation:
- PLC Ladder Diagram overview.
- Startup and shutdown sequences.
- Product and batch counting logic.
- Production progress calculations.
- HMI overview.
- Fault-handling demonstrations.

## Testing and Verification

Each implemented feature will be tested individually to verify that the expected PLC behavior matches the actual simulation results.

Testing documentation will use the following format:

| Test ID | Test | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| CT-01 | Product sensor detection | Counter increases by one | Documented in test results | Completed |
| CT-02 | Product counter reset | Counter returns to zero | Documented in test results | Completed |
| CT-03 | Batch completion | Batch completion condition activates at target | Documented in test results | Completed |

Additional test cases will be added as new features are developed.

## Current Status

The project currently has implemented startup and shutdown sequences, product detection and counting, and batch production management using CTU counters.

The HMI is under development, with the equipment status section and production counters already added.

Work is currently focused on calculating production progress using REAL data types and validating production targets to prevent invalid division operations. The calculation and its reset behavior are still being verified.

Initial fault-handling features and more advanced production-management functions remain on the development roadmap.

## Future Improvements

Planned improvements include:

### Production Management
- Complete batch progress calculations.
- Implement completed production quota progress.
- Connect production calculations to the HMI.
- Develop a controlled batch changeover process that preserves production counts and handles products already in an active batch.

### HMI Development
- Complete operator controls.
- Add production settings and target adjustment.
- Develop an alarm summary and alarm messages.
- Improve operator feedback and visualization.

### Fault Detection and Handling
- Motor overload and overtemperature detection.
- Manual motor fault reset.
- Running-feedback failure detection.
- Start/stop command failure detection.
- Sensor stuck-ON and stuck-OFF detection.
- Sensor signal-loss and out-of-range detection.
- Alarm history and recommended operator actions.

### Maintenance and Monitoring
- Motor runtime monitoring.
- Maintenance reminders.
- Equipment operating-status monitoring.

Planned features will be moved into the Features section once they have been implemented, tested, and verified.


