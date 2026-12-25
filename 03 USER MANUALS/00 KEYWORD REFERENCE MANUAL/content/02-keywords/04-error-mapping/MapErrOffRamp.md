---
keyword: MapErrOffRamp
availability:
- controller
- ci-master
can_code: 454
attributes:
  access: rw
  scope: axis
  flash: true
  type: scalar
  array_size: 1
  data_type: int32
  ok_in_motion: true
  ok_motor_on: true
  units: none
  range:
  - 1
  - 2147483647
  default: 16384
  scaling: 1.0
  implemented: final
overrides:
  agd155-ec:
    default: 16000
  agd155-ec-var34:
    default: 16000
  agd155-ec-var34-3:
    default: 16000
  agd156-ec:
    default: 16000
  agd101-ec-34a:
    default: 16000
  agd101-ec-17a:
    default: 16000
  agm800-ec:
    default: 16000
summary: Rate at which the map error offset ramps toward its target.
last_updated: '2026-12-18'
doc_revision: '2026.12'
---
# MapErrOffRamp

> **AGM800-EC, AGD155-EC, AGD156-EC, AGD101-EC** — The slew rate remains in counts/s. Each cycle applies `MapErrOffRamp / 16000` counts before the target clamp, using the 62.5 µs cycle period. The default and rate example below, written for 16,384 Hz products, must not be read as an EC clock frequency. See [Timing and units at 16,000 Hz](../01-system/03-timing/AGM800-EC-units.md).

Rate at which the map error offset ramps toward its target.

## Overview

`MapErrOffRamp` sets the slew rate at which the *applied* offset converges to the [MapErrOffset](MapErrOffset.md) target. Slewing the offset rather than applying it as a step avoids an abrupt position jump in the corrected feedback. A higher value converges faster. It is distinct from [MapErrOnStep](MapErrOnStep.md), which controls the separate engage/disengage ramp of the whole correction, and [MapType](MapType.md), which enables the mapping.

It is an axis-scoped parameter saved to flash and can be changed at any time, including during motion.

## How it works

The rate is in **encoder counts per second**. Each control cycle the controller moves the applied offset toward the [MapErrOffset](MapErrOffset.md) target by `MapErrOffRamp × SampleTime` counts (i.e. `MapErrOffRamp / (samples per second)` counts per cycle), clamping exactly onto the target on the cycle it would overshoot. The default `16384` equals one sampling-rate unit, so at the base sample rate the offset moves about 16384 counts per second. Setting a small value makes a deliberate, slow trim; a large value approaches a step.

## Examples

```text
AMapErrOffRamp=16384 ; default slew rate (~16384 counts/s at base rate)
AMapErrOffRamp       ; read the current slew rate
```

### Edge cases

- **Out of range** — values outside `1`–`2 147 483 647` are rejected; the minimum is `1` to guarantee progress.
- **Mapping off** ([MapType](MapType.md) = 0) — value is stored but does not affect the feedback until mapping engages.
- **Simulation motor** — mapping is skipped; the slew has no observable effect.
- **In motion** — allowed; the offset continues to slew while moving.
- **Save** — flash-saveable.

## See also

- [MapErrOffset](MapErrOffset.md) — the target offset this keyword slews toward
- [MapErrOnStep](MapErrOnStep.md) — separate engage/disengage ramp of the whole correction
- [MapType](MapType.md) — enables the error mapping
- [Pos](../10-motion/01-kinematics-status/Pos.md) — corrected feedback affected by the offset
