---
keyword: ExtCurrCmdVal
summary: Read-only array reporting the actual DAC code sent to the digital-SPI external amplifier, per phase.
availability:
- controller
- ci-master
can_code: 868
attributes:
  access: ro
  scope: axis
  flash: false
  type: array
  array_size: 3
  data_type: int32
  ok_in_motion: true
  ok_motor_on: true
  units: none
  range:
  - -1
  - 65536
  default: 32768
  scaling: 1.0
  implemented: final
overrides: {}
last_updated: '2026-11-24'
doc_revision: '2026.11'
---
# ExtCurrCmdVal

Read-only array reporting the actual DAC code sent to the digital-SPI external amplifier, per phase.

With the axis in digital-SPI amplifier mode ([AmpType](../../02-motor-and-amplifier/AmpType.md) = 8), use these commands to check the two phase outputs on axis A.

```text
AExtCurrCmdVal[1]
AExtCurrCmdVal[2]
```

Index 1 is phase A and index 2 is phase B. The reading is the command sent to the amplifier, in counts from 0 to 65535. A zero phase-current command with zero offset reads 32768. See [ExtAmpConfig](ExtAmpConfig.md) for the phase command offsets.
