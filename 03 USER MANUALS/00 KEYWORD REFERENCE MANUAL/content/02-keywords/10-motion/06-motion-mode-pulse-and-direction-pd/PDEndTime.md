---
keyword: PDEndTime
summary: Settling-check delay (ms) after PDPos and the position reference stop changing.
availability:
- controller
- ci-master
can_code: 414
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
  default: 16
  scaling: 16.384
  implemented: final
overrides:
  agd155-ec:
    range:
    - 0
    - 160000
    scaling: 16.0
  agd155-ec-var34:
    range:
    - 0
    - 160000
    scaling: 16.0
  agd155-ec-var34-3:
    range:
    - 0
    - 160000
    scaling: 16.0
  agd156-ec:
    range:
    - 0
    - 160000
    scaling: 16.0
  agd101-ec-34a:
    range:
    - 0
    - 160000
    scaling: 16.0
  agd101-ec-17a:
    range:
    - 0
    - 160000
    scaling: 16.0
  agm800-ec:
    range:
    - 0
    - 160000
    scaling: 16.0
last_updated: '2026-12-18'
doc_revision: '2026.12'
---
# PDEndTime

> **AGM800-EC, AGD155-EC, AGD156-EC, AGD101-EC** — This keyword remains in milliseconds. These products convert at **16 samples/ms** (62.5 µs per sample), with integer rounding where required. The 16.384 samples/ms calculations below apply to 16,384 Hz products. Product-dependent raw sample limits and defaults must be read from the controller metadata. See [Timing and units at 16,000 Hz](../../01-system/03-timing/AGM800-EC-units.md).

Settling-check delay (ms) after PDPos and the position reference stop changing.

## Overview

`PDEndTime` is the waiting time, in milliseconds, that must elapse after the pulse-direction input and the generated position reference both stop changing, before the controller begins checking the settling status [InTargetStat](../05-motion-status/InTargetStat.md). Because both direct and indirect pulse-and-direction motion stay in the moving state as long as commands keep arriving, this delay prevents premature in-target reporting when a stream of pulses pauses briefly. It applies to both direct ([MotionMode](../02-motion-configuration/MotionMode.md) = 3) and indirect (`MotionMode` = 4) P/D motion.

## How it works

The settling check runs every control cycle during P/D motion:

- When both the P/D delta and the reference derivative are zero, an internal counter increments. Once it reaches `PDEndTime`, in-target checking begins (`InTargetStat` moves from "in motion" to "waiting target time", then evaluates [InTargetTol](../05-motion-status/InTargetTol.md)/`InTargetTime` as usual).
- If *either* the input or the reference moves again, the counter is reset to 0 and `InTargetStat` returns to "in motion".

`PDEndTime` is **stored internally in control samples** but exchanged with the host **in milliseconds**: the keyword has a samples-to-ms scaling (16.384 samples/ms), so reading or writing it uses ms while the comparison counter counts samples. The default internal value is 16 samples (≈ 1 ms); the maximum is 10 s.

## Examples

```text
APDEndTime=1         ; wait ~1 ms of no change before checking settling (default)
APDEndTime=50        ; wait 50 ms of no change
APDEndTime          ; read the current value (ms)
```

## See also

- [InTargetStat](../05-motion-status/InTargetStat.md) — settling status checked after this delay
- [PDPos](PDPos.md) — counter whose changes (via the P/D delta) reset the timer
- [MotionMode](../02-motion-configuration/MotionMode.md) — applies in direct (3) and indirect (4) P/D motion
