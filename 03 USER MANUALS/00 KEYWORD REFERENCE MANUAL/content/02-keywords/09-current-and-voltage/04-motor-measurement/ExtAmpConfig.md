---
keyword: ExtAmpConfig
summary: Current-feedback scale and per-phase command and feedback offsets for external amplifiers.
can_code: 866
availability:
- controller
- ci-master
attributes:
  access: rw
  scope: axis
  flash: true
  type: array
  array_size: 6
  data_type: float32
  ok_in_motion: true
  ok_motor_on: true
  units: none
  range:
  - -4000.0
  - 4000.0
  default: 0.0
  scaling: 1.0
  implemented: final
overrides: {}
last_updated: '2026-11-24'
doc_revision: '2026.11'
---
# ExtAmpConfig

Current-feedback scale and per-phase command and feedback offsets for external amplifiers.

Use the entries below for the indicated hardware. Save the configuration to retain it across power cycles.

| Index | Setting | Unit or interpretation | Default |
| --- | --- | --- | --- |
| 1 | Current-feedback scale, both phases | ADP03, ADP04 and ADP05. Feedback change in mA per input count. The sign sets the feedback polarity. | 0 in a default parameter set. At adapter power-up, a zero is initialized to −1.049041748046875. |
| 2 | Phase A command offset | Added to the phase command in mA (AmpType = 8) | 0 mA |
| 3 | Phase B command offset | Added to the phase command in mA (AmpType = 8) | 0 mA |
| 4 | Phase A feedback zero offset | Subtracted from the phase reading in mA (ADP05) | 0 mA |
| 5 | Phase B feedback zero offset | Subtracted from the phase reading in mA (ADP05) | 0 mA |

An existing nonzero scale is retained at adapter power-up. On ADP05, each phase uses its own feedback offset. An offset of +25 mA subtracts 25 mA from that phase’s scaled reading.
