---
keyword: ScheduleTime
summary: The dwell time, in milliseconds, used by the time-based gain-scheduling modes to delay the switch back to the steady-state gain set.
availability:
- controller
- ci-master
can_code: 262
attributes:
  access: rw
  scope: axis
  flash: true
  type: scalar
  array_size: 1
  data_type: int32
  ok_in_motion: true
  ok_motor_on: true
  units: scaling
  range:
  - 0
  - 163840
  default: 512
  scaling: 16.384
  implemented: final
overrides:
  agd155-ec:
    range:
    - 0
    - 160000
    default: 500
    scaling: 16.0
  agd155-ec-var34:
    range:
    - 0
    - 160000
    default: 500
    scaling: 16.0
  agd155-ec-var34-3:
    range:
    - 0
    - 160000
    default: 500
    scaling: 16.0
  agd156-ec:
    range:
    - 0
    - 160000
    default: 500
    scaling: 16.0
  agd101-ec-34a:
    range:
    - 0
    - 160000
    default: 500
    scaling: 16.0
  agd101-ec-17a:
    range:
    - 0
    - 160000
    default: 500
    scaling: 16.0
  agm800-ec:
    range:
    - 0
    - 160000
    default: 500
    scaling: 16.0
last_updated: '2026-12-18'
doc_revision: '2026.12'
---
# ScheduleTime

> **AGM800-EC, AGD155-EC, AGD156-EC, AGD101-EC** — This keyword remains in milliseconds. These products convert at **16 samples/ms** (62.5 µs per sample), with integer rounding where required. The 16.384 samples/ms calculations below apply to 16,384 Hz products. Product-dependent raw sample limits and defaults must be read from the controller metadata. See [Timing and units at 16,000 Hz](../../01-system/03-timing/AGM800-EC-units.md).

The dwell time, in milliseconds, used by the time-based gain-scheduling modes to delay the switch back to the steady-state gain set.

## Overview

`ScheduleTime` sets the hold-off interval used by the gain-scheduling modes that switch sets based on a timer after a triggering condition clears. It applies to [ScheduleMode](ScheduleMode.md) values `2`, `6`, `7`, `11` and `12`. The value is in milliseconds.

## How it works

In each of the time-based modes, the controller runs a timer that resets while the triggering condition is active and accumulates once it clears. The active gain set is held at an intermediate value until the timer reaches `ScheduleTime`, after which the controller switches to the steady-state set:

![Time-based dwell: trigger clears, timer counts to ScheduleTime, gain set then switches to steady-state](schedule-time-dwell.svg)

- **Optimal settling by time (2):** while in motion, set 1; after motion stops, set 2 is held for `ScheduleTime`, then set 3.
- **Quiet standing (6):** set 2 while in motion and for `ScheduleTime` after motion stops, then set 1 once stationary longer than `ScheduleTime`.
- **By PD pulses (7):** set 2 while pulse-and-direction velocity is non-zero; set 1 resumes once pulses have been absent continuously for `ScheduleTime`.
- **CNC motions (11, 12):** after a non-linear (corner/arc) segment is followed by a linear segment, an intermediate settling set is held for `ScheduleTime` before reverting to the linear-segment set.

## Examples

```text
AScheduleTime=50             ; 50 ms hold-off for the time-based schedule modes
AScheduleMode[1]=2           ; optimal settling by time, using ScheduleTime
```

### Worked example: 50 ms settling window

With `ScheduleMode = 2` and `ScheduleTime = 50`, the timeline at the end of a move is:

- `t = 0` (motion stops): timer starts; active set jumps from set 1 to set 2.
- `t = 0` to `t = 50 ms`: set 2 remains active (intermediate settling gains).
- `t = 50 ms` onward: timer has reached `ScheduleTime`; active set switches to set 3 and stays there until the next motion starts.

If a new motion begins before the 50 ms expires, the timer resets and the active set goes back to set 1 immediately.

## See also

- [ScheduleMode](ScheduleMode.md) — modes 2, 6, 7, 11 and 12 use this timing
- [ScheduleSet](ScheduleSet.md) — set currently selected
- [InTargetStat](../../10-motion/05-motion-status/InTargetStat.md) — in-target/in-motion state used by the settling modes
- [PDVel](../../10-motion/06-motion-mode-pulse-and-direction-pd/PDVel.md) — pulse-and-direction velocity used by mode 7
