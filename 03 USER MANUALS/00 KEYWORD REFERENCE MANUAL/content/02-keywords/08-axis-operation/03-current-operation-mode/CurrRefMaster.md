---
summary: Index of the master axis whose current reference a slave drive copies.
keyword: CurrRefMaster
availability:
- controller
- ci-master
can_code: 553
attributes:
  access: rw
  scope: axis
  flash: true
  type: scalar
  array_size: 1
  data_type: int32
  ok_in_motion: false
  ok_motor_on: false
  units: none
  range:
  - 0
  - 2
  default: 0
  scaling: 1.0
  implemented: final
overrides:
  ci-master:
    range:
    - 0
    - 7
  agd155-af-2a06:
    range:
    - 0
    - 0
  agd155-af-2a10:
    range:
    - 0
    - 0
  agd155-ec:
    range:
    - 0
    - 0
  agd155-ec-var34:
    range:
    - 0
    - 0
  agd155-ec-var34-3:
    range:
    - 0
    - 0
  agd156-ec:
    range:
    - 0
    - 0
  agd101-ec-34a:
    range:
    - 0
    - 0
  agd101-ec-17a:
    range:
    - 0
    - 0
  agm800-ec:
    range:
    - 0
    - 5
last_updated: '2026-11-30'
doc_revision: '2026.11'
---
# CurrRefMaster

Index of the master axis whose current reference a slave drive copies.

## Overview

`CurrRefMaster` is the index of the master axis (0-based) used in slave-drive mode: the slave axis copies its current reference (`CurrRef`) from the `CurrRef` of the master axis. It is applicable only when [CurrCmdSrc](CurrCmdSrc.md) = 3.

## How it works

Each control cycle, while in current mode with `CurrCmdSrc` = 3, the firmware sets this axis' `CurrRef` directly equal to `CurrRef[CurrRefMaster]` — i.e. it tracks the master axis' current reference sample-for-sample. The master index is a plain 0-based axis number:

| Value | Axis |
|-------|------|
| 0     | A    |
| 1     | B    |
| …     | …    |

The duration of slave-drive operation is governed by [CurrCmdHTime](CurrCmdHTime.md)`[1]` exactly as for the analog source: if `CurrCmdHTime[1]` is negative the slave follows the master indefinitely; if it is 0 or positive the axis returns to position mode when [CurrCmdCntr](CurrCmdCntr.md) exceeds it. No ramp ([CurrCmdSlope](CurrCmdSlope.md)) or table stepping applies in this source.

> **Note:** `CurrRefMaster` cannot be changed while the motor is on or in motion. Configure it before enabling slave-drive operation.

## Examples

```text
ACurrCmdSrc=3        ; follow a master axis (slave drive)
ACurrRefMaster=0     ; copy current reference from axis A
```

### Edge cases

- **Motor on / in motion at write** — rejected. Configure with the motor off.
- **`CurrCmdSrc ≠ 3`** — the value is stored but the slave does not follow anything.
- **Self-reference** — pointing at the same axis as the slave makes the copy a no-op (the axis copies its own `CurrRef`), so `CurrRef` freezes at the value it held when current mode was entered.
- **Master axis not in current mode** — the slave still copies `CurrRef[master]`; if the master is in position or velocity mode, the slave follows whatever the position / velocity loop holds in `CurrRef`.
- **Out of range** — values beyond the number of axes are rejected.
- **Save** — flash-saveable.
- **Platform** — Standalone and Central-i v5. Following a different axis requires a multi-axis controller.

## See also

- [CurrCmdSrc](CurrCmdSrc.md) — selects master-axis current command (value 3)
- [CurrCmdHTime](CurrCmdHTime.md) — `[1]` sets how long the slave follows the master
- [Current operation mode](00-overview.md) — overview of current-mode keywords
