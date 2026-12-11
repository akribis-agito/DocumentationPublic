---
keyword: SettleTol
summary: Position tolerances of settling windows A, B, C and the always-on window.
availability:
- controller
- ci-master
can_code: 978
attributes:
  access: rw
  scope: axis
  flash: true
  type: array
  array_size: 5
  data_type: int32
  ok_in_motion: true
  ok_motor_on: true
  units: user
  range:
  - 0
  - 2147483647
  default: 10
  scaling: 1.0
  implemented: final
overrides: {}
last_updated: '2026-12-09'
doc_revision: '2026.12'
---
# SettleTol

Position tolerances of settling windows A, B, C and the always-on window.

## Overview

`SettleTol` sets the tolerance on `|PosErr|` for each window reported in [SettleStat](SettleStat.md). It does not affect [InTargetTol](InTargetTol.md) or [InTargetStat](InTargetStat.md).

| Index | Window |
|----|----|
| 1 | A (after motion) |
| 2 | B (after motion) |
| 3 | C (after motion) |
| 4 | Always-on |

## How it works

A window is "inside" while $|\text{PosErr}| \le \text{SettleTol}[n]$. The value is in user units, like [PosErr](../01-kinematics-status/PosErr.md). The default is `10` for every index; it is saved to flash and can be changed in motion. Parameter files saved by firmware without this keyword load the default.

Windows A, B and C are independent: they need not be nested, but a wider window is normally entered first, so with `SettleTol[1] > SettleTol[2] > SettleTol[3]` the settle times in [SettleMeas](SettleMeas.md) satisfy A ≤ B ≤ C.

## Examples

```text
ASettleTol[1]=300
ASettleTol[2]=100
ASettleTol[3]=30
ASettleTol[4]=1000
```

### Edge cases

- **`SettleTol[n] = 0`:** needs an exact-zero `PosErr`.
- **Index 0:** not used; indexes start at 1.

## See also

- [SettleStat](SettleStat.md), [SettleTime](SettleTime.md), [SettleMeas](SettleMeas.md)
- [InTargetTol](InTargetTol.md) — the single window behind `InTargetStat`, unchanged
