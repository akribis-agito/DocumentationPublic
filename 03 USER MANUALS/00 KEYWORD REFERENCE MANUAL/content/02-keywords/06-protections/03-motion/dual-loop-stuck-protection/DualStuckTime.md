---
keyword: DualStuckTime
summary: Consecutive cycles the dual-loop feedback mismatch may persist before tripping.
availability:
- controller
- ci-master
can_code: 158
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
  - 2147483647
  default: 4096
  scaling: 16.384
  implemented: final
overrides:
  agd155-ec:
    scaling: 16.0
  agd155-ec-var34:
    scaling: 16.0
  agd155-ec-var34-3:
    scaling: 16.0
  agd156-ec:
    scaling: 16.0
  agd101-ec-34a:
    scaling: 16.0
  agd101-ec-17a:
    scaling: 16.0
  agm800-ec:
    scaling: 16.0
last_updated: '2026-12-18'
doc_revision: '2026.12'
---
# DualStuckTime

> **AGM800-EC, AGD155-EC, AGD156-EC, AGD101-EC** — This keyword remains in milliseconds. These products convert at **16 samples/ms** (62.5 µs per sample), with integer rounding where required. The 16.384 samples/ms calculations below apply to 16,384 Hz products. The default remains 4096 internal samples: **256 ms on AGM800-EC**, versus 250 ms on AGM800. Other product-dependent raw sample limits must be read from the controller metadata. See [Timing and units at 16,000 Hz](../../../01-system/03-timing/AGM800-EC-units.md).

Consecutive cycles the dual-loop feedback mismatch may persist before tripping.

## Overview

`DualStuckTime` is how long the dual-loop feedback mismatch may persist before the dual-stuck fault fires. You set it in milliseconds; the keyword carries a samples-to-milliseconds scaling, and internally it is compared against a sample counter (1 control sample ≈ 61.0 µs at the standard 16 kHz control rate; the value you set in ms is stored internally as value·16.384 samples). The default is `4096`.

## How it works

When dual-loop is enabled, each control sample the firmware tests whether the two feedbacks' velocity difference exceeds [DualStuckVel](DualStuckVel.md):

```text
increment the dual-stuck counter
if the dual-stuck counter has reached DualStuckTime
    turn the axis off and log the fault
```

- The internal counter increments once per sample for as long as the mismatch exceeds `DualStuckVel`; any in-tolerance sample resets it to `0`. The fault requires a single unbroken run of `DualStuckTime`.
- On reaching the threshold, the axis is turned off and [ConFlt](../../../07-status-and-faults/ConFlt.md) records ConFlt code 1049 (dual-loop stuck).
- The whole check is gated on `DualLoopOn`, so on single-loop axes the counter never runs.

A larger `DualStuckTime` tolerates longer transient divergences (e.g. during aggressive transients where the two feedbacks momentarily disagree); a smaller value reacts faster to a genuinely slipping or broken coupling.

### Edge cases

- **Motor off:** the dual-loop check stops running and its internal counter holds (freezes) its last value. The counter is cleared only at power-up and whenever a sample falls back within tolerance while the motor is on, not on motor-off.
- **`DualLoopOn = 0`:** the entire dual-stuck path is skipped — the counter never runs.
- **Pseudo dual-loop ([DualEncSwapOn](../../../11-control-tuning/02-dual-loop-control/DualEncSwapOn.md) = 1):** the check is suspended while pseudo dual-loop is active and runs only while true dual-loop is engaged ([DualLoopStat](../../../11-control-tuning/02-dual-loop-control/DualLoopStat.md) = 2); under range-limited switching ([DualEncMode](../../../11-control-tuning/02-dual-loop-control/DualEncMode.md) = 1) it is therefore active only inside the true dual-loop range. With `DualEncSwapOn = 0` it is always active whenever `DualLoopOn` is non-zero.
- **`DualStuckTime = 0`:** the counter reaches the limit on the first over-tolerance sample, so the protection trips immediately (no debouncing).
- **Range overflow:** writes outside `0…2147483647` are rejected with an out-of-range error; the stored value is left unchanged.
- **Clearing the fault:** ConFlt code 1049 clears on re-enable ([MotorOn](../../../08-axis-operation/01-general-keywords/MotorOn.md) = 1) or by writing `AConFlt=0`; the [ErrLog](../../../07-status-and-faults/ErrLog.md) entry persists.
- **HWProtectBits / ProtectMask:** the dual-loop-stuck trip is not maskable through [ProtectMask](../../01-general-protection/ProtectMask.md) (that mask covers hardware-protection bits only).

## Examples

```text
ADualStuckTime[1]=4096   ; how long the feedback mismatch may persist before tripping
ADualStuckTime[1]        ; read back
```

## See also

- [DualStuckVel](DualStuckVel.md) — the tolerated velocity-difference threshold
- [ConFlt](../../../07-status-and-faults/ConFlt.md) — records fault code 1049 (dual-loop stuck)
