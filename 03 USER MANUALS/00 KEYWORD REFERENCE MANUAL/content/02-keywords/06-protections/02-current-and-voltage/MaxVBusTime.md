---
keyword: MaxVBusTime
summary: How long bus voltage may stay above the MaxVBus limit before tripping.
availability:
- controller
- ci-master
can_code: 93
attributes:
  access: rw
  scope: non-axis
  flash: true
  type: scalar
  array_size: 1
  data_type: int32
  ok_in_motion: true
  ok_motor_on: true
  units: scaling
  range:
  - 0
  - 50000
  default: 0
  scaling: 16.384
  implemented: final
overrides:
  ci-master:
    scope: axis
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
# MaxVBusTime

> **AGM800-EC, AGD155-EC, AGD156-EC, AGD101-EC** — This keyword remains in milliseconds. These products convert at **16 samples/ms** (62.5 µs per sample), with integer rounding where required. The 16.384 samples/ms calculations below apply to 16,384 Hz products. Product-dependent raw sample limits and defaults must be read from the controller metadata. See [Timing and units at 16,000 Hz](../../01-system/03-timing/AGM800-EC-units.md).

How long bus voltage may stay above the MaxVBus limit before tripping.

## Overview

`MaxVBusTime` is the time the bus voltage may remain above the [MaxVBus](MaxVBus.md) limit before the axis is disabled. It adds tolerance for brief transients; for a hard, instantaneous ceiling use [MaxVBusAbs](MaxVBusAbs.md).

## How it works

The drive keeps an over-voltage timer. On each periodic bus check, if `VBus ≥ MaxVBus` the timer is accumulated, otherwise it is reset to 0. When the timer reaches `MaxVBusTime` while still over the limit and the motor is on, the [MaxVBus](MaxVBus.md) trip fires ([ConFlt](../../07-status-and-faults/ConFlt.md) shows fault code 1008). With the default `MaxVBusTime = 0` the over-voltage trip is effectively immediate on the next check.

![Timeline showing VBus rising above MaxVBus, the over-voltage timer accumulating, and the trip firing when the timer reaches MaxVBusTime with the axis still over the limit](maxvbus-time-window.svg)

> **Note:** the drive uses this delay mechanism only for the *over*-voltage ([MaxVBus](MaxVBus.md)) path. The under-voltage ([MinVBus](MinVBus.md)) trip and the absolute ceiling ([MaxVBusAbs](MaxVBusAbs.md)) act without this delay.

> **Worked example:** with `MaxVBus = 80000` (80 V) and `MaxVBusTime = 1000` (ms), a regeneration spike to 82 V for 700 ms is tolerated (the timer is reset when `VBus` falls back). The axis only trips if the bus voltage stays at or above `MaxVBus` continuously for 1000 ms.

### Edge cases

- **Motor off:** the over-voltage timer accumulates and the [StatReg](../../07-status-and-faults/StatReg.md) over-voltage status updates whenever `VBus ≥ MaxVBus` regardless of `MotorOn`, but the actual trip (disabling the axis and recording the fault) only fires while the motor is on. When the motor is off there is no over-voltage trip; the [MaxVBusAbs](MaxVBusAbs.md) ceiling is what blocks re-enabling if the bus is too high.
- **Mode dependency:** the timer runs regardless of operation mode.
- **`MaxVBusTime = 0`:** the over-voltage trip is effectively immediate on the next bus check (no tolerance for transients).
- **Applies only to over-voltage:** [MinVBus](MinVBus.md) and [MaxVBusAbs](MaxVBusAbs.md) do not use this delay.
- **Range overflow:** writes outside `0…50000` are clamped to the keyword `range`.
- **HWProtectBits / ProtectMask:** the bus-voltage trip is not maskable through [ProtectMask](../01-general-protection/ProtectMask.md).

## Examples

```text
AMaxVBusTime=1000    ; allow brief over-voltage excursions before tripping
```

## See also

- [MaxVBus](MaxVBus.md) — the over-voltage limit this delay applies to
- [MinVBus](MinVBus.md) — under-voltage limit (no delay)
- [MaxVBusAbs](MaxVBusAbs.md) — instantaneous trip (no delay)
- [ConFlt](../../07-status-and-faults/ConFlt.md) — fault 1008 raised when the delay expires
