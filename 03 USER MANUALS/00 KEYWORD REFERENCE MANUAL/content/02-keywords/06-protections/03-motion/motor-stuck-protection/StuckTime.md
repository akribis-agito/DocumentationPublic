---
keyword: StuckTime
summary: Duration the stuck condition must persist before the axis is flagged stuck.
availability:
- controller
- ci-master
can_code: 88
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
# StuckTime

> **AGM800-EC, AGD155-EC, AGD156-EC, AGD101-EC** — This keyword remains in milliseconds. These products convert at **16 samples/ms** (62.5 µs per sample), with integer rounding where required. The 16.384 samples/ms calculations below apply to 16,384 Hz products. The default remains 4096 internal samples: **256 ms on AGM800-EC**, versus 250 ms on AGM800. Other product-dependent raw sample limits must be read from the controller metadata. See [Timing and units at 16,000 Hz](../../../01-system/03-timing/AGM800-EC-units.md).

Duration the stuck condition must persist before the axis is flagged stuck.

## Overview

`StuckTime` is how long the stuck condition must hold continuously before the motor-stuck fault fires. The stuck condition is current at or above [StuckCurr](StuckCurr.md) **and** speed at or below [StuckVel](StuckVel.md). The keyword carries a samples-to-milliseconds scaling, so you set the value in milliseconds; internally it is compared against a sample counter. When you write the keyword the value (in ms) is multiplied by 16.384 to obtain the internal sample count, and when you read it back the displayed value equals the internal sample count divided by 16.384 — so it round-trips in ms. (At the standard 16 kHz control rate 1 control sample ≈ 61.0 µs, so 250 ms ≈ 4096 internal samples.) The default of 250 ms corresponds to 4096 internal samples.

## How it works

The firmware keeps an internal sample counter:

```text
increment the stuck counter
if the stuck counter has reached StuckTime
    turn the axis off and log the fault
```

- The counter increments by one each control sample for as long as the AND-ed [StuckCurr](StuckCurr.md)/[StuckVel](StuckVel.md) condition is true.
- The instant any sample breaks the condition, the counter is reset to `0`. The fault therefore requires a single unbroken run of `StuckTime`; intermittent stalls do not accumulate.
- When the counter reaches `StuckTime`, the axis is turned off and [ConFlt](../../../07-status-and-faults/ConFlt.md) records ConFlt code 1007 (motor stuck).

### Edge cases

- **Motor off:** detection does not run; the counter is reset to `0` on motor-off.
- **Mode dependency:** same bypass list as [StuckCurr](StuckCurr.md) — effective only in position-control / velocity-control on non-stepper motors, and only behind the outer gate (motor on, a real — non-simulation — motor, on a current-commanded amplifier rather than a pulse-and-direction amplifier).
- **`StuckTime = 0`:** the counter reaches the limit on the first sample where the condition is true, so the protection trips immediately (no debouncing).
- **Range overflow:** writes outside `0…2147483647` are clamped to the keyword `range`.
- **Clearing the fault:** ConFlt code 1007 clears on re-enable ([MotorOn](../../../08-axis-operation/01-general-keywords/MotorOn.md) = 1) or by writing `AConFlt=0`; the [ErrLog](../../../07-status-and-faults/ErrLog.md) entry persists.
- **HWProtectBits / ProtectMask:** the motor-stuck trip is not maskable through [ProtectMask](../../01-general-protection/ProtectMask.md) (that mask covers hardware-protection bits only).

![Motor-stuck detection logic](stuck-logic.svg)

The control loop runs at a fixed sample rate, so larger `StuckTime` tolerates a longer momentary stall before tripping. Setting it small makes the protection react quickly but increases the chance of nuisance trips during legitimate high-load, low-speed phases.

## Examples

```text
AStuckTime[1]=250     ; require 250 ms of unbroken stuck condition (the default)
AStuckTime[1]         ; read back (returns the value in ms)
```

## See also

- [StuckCurr](StuckCurr.md) — current threshold; also lists the mode bypasses
- [StuckVel](StuckVel.md) — velocity threshold
- [ConFlt](../../../07-status-and-faults/ConFlt.md) — records fault code 1007 (motor stuck)
