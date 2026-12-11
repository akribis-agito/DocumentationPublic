---
keyword: SettleTime
summary: Dwell time inside each settling window before its SettleStat bit is set.
availability:
- controller
- ci-master
can_code: 979
attributes:
  access: rw
  scope: axis
  flash: true
  type: array
  array_size: 5
  data_type: int32
  ok_in_motion: true
  ok_motor_on: true
  units: scaling
  range:
  - 0
  - 163840
  default: 0
  scaling: 16.384
  implemented: final
overrides:
  agd155-ec:
    range:
    - 0
    - 160000
    default: 0
    scaling: 16.0
  agd155-ec-var34:
    range:
    - 0
    - 160000
    default: 0
    scaling: 16.0
  agd155-ec-var34-3:
    range:
    - 0
    - 160000
    default: 0
    scaling: 16.0
  agd156-ec:
    range:
    - 0
    - 160000
    default: 0
    scaling: 16.0
  agd101-ec-34a:
    range:
    - 0
    - 160000
    default: 0
    scaling: 16.0
  agd101-ec-17a:
    range:
    - 0
    - 160000
    default: 0
    scaling: 16.0
  agm800-ec:
    range:
    - 0
    - 160000
    default: 0
    scaling: 16.0
last_updated: '2026-12-09'
doc_revision: '2026.12'
---
# SettleTime

Dwell time inside each settling window before its SettleStat bit is set.

## Overview

`SettleTime[n]` is how long `|PosErr|` must stay inside [SettleTol](SettleTol.md)`[n]` before the matching [SettleStat](SettleStat.md) bit is set. Indexes match `SettleTol`: 1–3 are windows A–C, 4 is the always-on window. It does not affect [InTargetTime](InTargetTime.md).

## How it works

The value is entered and read in milliseconds and kept internally in controller cycles. The dwell counter restarts whenever the error leaves the window. The default is `0` for every index: the bit is set in the first cycle the error is inside the window. It is saved to flash and can be changed in motion.

## Examples

```text
ASettleTime[1]=2     ; window A must hold 2 ms
ASettleTime[4]=0     ; always-on bit follows the error with no dwell
```

### Edge cases

- **Index 0:** not used; indexes start at 1.
- **Range:** 0 to 10 s.

## See also

- [SettleStat](SettleStat.md), [SettleTol](SettleTol.md), [SettleMeas](SettleMeas.md)
- [InTargetTime](InTargetTime.md) — dwell of `InTargetStat`, unchanged
