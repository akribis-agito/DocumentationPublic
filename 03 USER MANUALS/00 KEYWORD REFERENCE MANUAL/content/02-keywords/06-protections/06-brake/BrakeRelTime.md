---
keyword: BrakeRelTime
summary: Delay after releasing the static brake before motion is allowed (BrakeMode 3).
availability:
- controller
- ci-master
can_code: 382
attributes:
  access: rw
  scope: axis
  flash: true
  type: scalar
  array_size: 1
  data_type: int32
  ok_in_motion: false
  ok_motor_on: true
  units: scaling
  range:
  - 164
  - 13107
  default: 1638
  scaling: 16.384
  implemented: final
overrides:
  agd155-ec:
    range:
    - 160
    - 12800
    default: 1600
    scaling: 16.0
  agd155-ec-var34:
    range:
    - 160
    - 12800
    default: 1600
    scaling: 16.0
  agd155-ec-var34-3:
    range:
    - 160
    - 12800
    default: 1600
    scaling: 16.0
  agd156-ec:
    range:
    - 160
    - 12800
    default: 1600
    scaling: 16.0
  agd101-ec-34a:
    range:
    - 160
    - 12800
    default: 1600
    scaling: 16.0
  agd101-ec-17a:
    range:
    - 160
    - 12800
    default: 1600
    scaling: 16.0
  agm800-ec:
    range:
    - 160
    - 12800
    default: 1600
    scaling: 16.0
last_updated: '2026-12-18'
doc_revision: '2026.12'
---
# BrakeRelTime

> **AGM800-EC, AGD155-EC, AGD156-EC, AGD101-EC** — This keyword remains in milliseconds. These products convert at **16 samples/ms** (62.5 µs per sample), with integer rounding where required. The 16.384 samples/ms calculations below apply to 16,384 Hz products. Product-dependent raw sample limits and defaults must be read from the controller metadata. See [Timing and units at 16,000 Hz](../../01-system/03-timing/AGM800-EC-units.md).

Sets the static-brake **release** delay — how long the axis waits after releasing the brake before allowing motion.

## Overview

A holding brake takes a finite time to physically open after it is energized. `BrakeRelTime` is the time the axis waits, after commanding the brake to release, before it permits motion. This protects the start of a move: the profiler is not allowed to run until the brake has had time to open, so the motor does not have to fight a partly-engaged brake.

`BrakeRelTime` is active **only** when [BrakeMode](BrakeMode.md) = 3 (automatic by motor-on state). In the other modes the value is stored but has no effect.

The value is a time in **milliseconds**, settable from about **10 ms to 800 ms**, defaulting to **100 ms**. (Internally the time is held in control samples; the controller converts your millisecond value to samples.)

## How it works

In [BrakeMode](BrakeMode.md) = 3, the standard motor-on sequence:

1. enables the motor;
2. commands the static brake to release (energize) and arms a timer for `BrakeRelTime`;
3. when that timer elapses, the lock request in [StatReg](../../07-status-and-faults/StatReg.md) bit 29 is cleared and motion is allowed.

The bit-29 clear is performed when the release timer elapses, not at the moment the release is commanded. Until then, motion you queue immediately after enabling the axis will not begin — it waits for the brake-release window to pass.

`BrakeRelTime` protects the **enable → motion** transition; the complementary [BrakeLockTime](BrakeLockTime.md) protects the **stop → disable** transition. Do not set `BrakeRelTime` to 0 in mode 3 — the timing logic relies on a non-zero delay; keep it at least a few milliseconds (the minimum is around 10 ms).

## Examples

```text
ABrakeUsed=1
ABrakeMode=3            ; automatic by motor-on state
ABrakeRelTime=200       ; wait 200 ms after release before allowing motion
ABrakeRelTime          ; read back the configured release delay
```

If a move stutters or the axis lurches at the very start of motion, increase `BrakeRelTime` so the brake is fully open before the profiler starts.

## See also

- [Static brake](Staticbrake.md) — overview, including the mode-3 timing diagram
- [BrakeLockTime](BrakeLockTime.md) — the complementary lock (engage) delay
- [BrakeMode](BrakeMode.md) — must be 3 for this delay to apply
- [MotorOn](../../08-axis-operation/01-general-keywords/MotorOn.md) — the enable sequence that applies the delay
