# Cooling Curve Analyzer

**Short description:** A PLC-based instrument for automatic detection of phase transition points on the cooling curve of tempered chocolate mass, with HMI visualization.

##  Problem solved
Analysis of the quality and quantity of formed crystals, and control of the tempering machine operation.

##  How it works
- The PLC reads temperature sensors (PT1000).
- A PID controller regulates the cooling process.
- The PLC analyzes the cooling curve directly in real time and produces the phase transition result immediately.
- The HMI displays the current cooling curve, instrument parameters, and the final result.
- The recorded curve and result are logged to a flash card for archiving.

The algorithm is implemented in IEC 61131-3 languages and is **platform-independent**. This ensures repeatability of the analysis logic (phase transition detection, signal processing) when ported to different PLC hardware. Hardware measurement repeatability is ensured by the design of the measuring cell and can be characterized experimentally.

##  Cooling Curve Examples

![Cooling curve reference](docs/images/reference_curve.png)
![Cooling curve sample 2](docs/images/curve_2.png)
![Cooling curve sample 3](docs/images/curve_3.png)

##  System Architecture

![Functional block diagram](docs/images/functional_block_diagram.png)

##  Phase Transition Detection — State Machine

![State machine](docs/images/phase_transition_state_machine.png)

##  Repository Structure
- `/hardware` — drawings of the cooling block and cover, wiring diagram
- `/docs` — algorithm description, analysis methodology, charts and diagrams
- `/data` — sample recorded cooling curves (if published)

##  License & Availability
This repository contains public documentation, diagrams, and demonstration data only. All rights reserved.

The PLC source code is proprietary and is not included in this repository. The complete software implementation and adaptation to a specific PLC platform are available separately under a commercial agreement (including on-site deployment or customer-specific development).




See [COPYRIGHT.md](COPYRIGHT.md) for details.
