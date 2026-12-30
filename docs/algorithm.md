# Algorithm Overview

The instrument operates as a deterministic PLC state machine.

## Processing stages
1. **Acquisition** — the PLC samples the temperature sensor at a fixed interval.
2. **Filtering** — noise reduction produces a stable cooling curve.
3. **Feature extraction** — the curve is evaluated for characteristic cooling behaviour.
4. **Phase transition detector** — identifies the start and end boundaries of the phase transition.
5. **Validation** — checks consistency and rejects invalid curves.
6. **Storage / HMI** — the validated result is shown on the HMI and logged to a flash card.

The algorithm does not depend on a specific PLC vendor and is implemented in IEC 61131-3 languages.
Detailed state transitions are shown in `../docs/images/phase_transition_state_machine.png`.
