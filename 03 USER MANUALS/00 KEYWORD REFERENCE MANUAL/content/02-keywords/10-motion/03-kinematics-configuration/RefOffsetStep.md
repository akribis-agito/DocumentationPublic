---
keyword: RefOffsetStep
summary: Velocity added to the position reference during a reference offset correction.
availability:
- controller
- ci-master
can_code: 166
attributes:
  access: rw
  scope: axis
  flash: false
  type: scalar
  array_size: 1
  data_type: int32
  ok_in_motion: true
  ok_motor_on: true
  units: user
  range:
  - -163840
  - 163840
  default: 0
  scaling: 1.0
  implemented: final
overrides:
  agd155-ec:
    range:
    - -160000
    - 160000
  agd155-ec-var34:
    range:
    - -160000
    - 160000
  agd155-ec-var34-3:
    range:
    - -160000
    - 160000
  agd156-ec:
    range:
    - -160000
    - 160000
  agd101-ec-34a:
    range:
    - -160000
    - 160000
  agd101-ec-17a:
    range:
    - -160000
    - 160000
  agm800-ec:
    range:
    - -160000
    - 160000
last_updated: '2026-12-18'
doc_revision: '2026.12'
---
# RefOffsetStep

Velocity added to the position reference during a reference offset correction.

## Overview

`RefOffsetStep` is a velocity, in counts/s or user units/s, that is added to the position reference during a reference offset correction. Together with [RefOffsetSamp](RefOffsetSamp.md), which sets the number of samples, it controls the rate at which a position correction is introduced into the reference trajectory. It is an axis-related parameter, not saved to flash, and can be changed at any time, including during motion.

## How it works

While a correction is armed ([RefOffsetSamp](RefOffsetSamp.md) `> 0`) and the axis is in motion, the controller adds `RefOffsetStep` to the high-precision reference accumulator on **every** servo cycle. The total shift is `RefOffsetStep × RefOffsetSamp / control rate` counts. The control rate is 16,000 Hz on AGM800-EC, AGD155-EC, AGD156-EC and AGD101-EC, and 16,384 Hz on most other products.

The velocity is the same on every product: `10000` shifts the reference by 10,000 counts per second. Embedded `UsrUnits` scaling applies. How long the correction takes follows the control rate, because [RefOffsetSamp](RefOffsetSamp.md) counts samples. Use small values: the offset bypasses the [Accel](Accel.md)/[Decel](Decel.md) profiler limits, so a large step produces a sharp velocity jump in the reference.

A positive `RefOffsetStep` shifts the reference forward, a negative value backward. See [RefOffsetSamp](RefOffsetSamp.md) for arming and auto-clear behaviour.

### Edge cases

- **Motor off / not in motion:** the value is held; no injection occurs (the countdown is also held).
- **Out-of-range write:** a value above 10 counts per sample, ±163840 on a 16,384 Hz product and ±160000 on a 16,000 Hz product, is rejected with an out-of-range error and the stored value is left unchanged (it is not clamped). The same range applies in v4 and v5.
- **Simulation mode (`MotorType` = 5):** unchanged.
- **ModRev wrap:** as for [RefOffsetSamp](RefOffsetSamp.md); the offset rides through the wrap.
- **Active fault:** the value is preserved but the countdown is cleared.
- **Large value:** a value equal to the control rate, `16384`, or `16000` on a 16,000 Hz product, is one count per sample. Set values larger than this carefully — they are large velocity steps in the reference and can saturate the velocity loop.
- **`RefOffsetStep = 0` with non-zero `RefOffsetSamp`:** the countdown still runs but injects nothing — a no-op.
- **Other motion modes:** runs in any mode that sets the in-motion bit.

## Examples

```text
ARefOffsetStep=16384 ; add 16384 counts/s while armed (1 count per cycle at 16384 Hz)
ARefOffsetStep=-4096 ; 4096 counts/s backward
ARefOffsetStep      ; query current value
```

## Changes between versions

The range of 10 counts per sample applies in both v4 and v5; the injection mechanism is unchanged.

## See also

- [RefOffsetSamp](RefOffsetSamp.md) — number of samples over which the offset is applied
- [PosRef](../01-kinematics-status/PosRef.md) — the reference accumulator the step is added to
