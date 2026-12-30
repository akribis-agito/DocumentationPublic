---
keyword: PosUnitGrp
summary: Read-only list of the keywords that belong to the position unit group.
availability:
- controller
- ci-master
can_code: 802
attributes:
  access: ro
  scope: non-axis
  flash: false
  type: array
  array_size: 40
  data_type: int32
  ok_in_motion: true
  ok_motor_on: true
  units: none
  range:
  - 0
  - 1023
  default: 0
  scaling: 1.0
  implemented: final
overrides: {}
last_updated: '2026-12-29'
doc_revision: '2026.12'
---
# PosUnitGrp

Read-only list of the keywords that belong to the position unit group.

## Overview

`PosUnitGrp` reports which keywords make up the **position** unit group of the global engineering-units feature. These are the position-related keywords whose values are reinterpreted together when the position engineering unit is changed through [PosUnitFct](PosUnitFct.md) and [PosUnitUnt](PosUnitUnt.md). The list is fixed by the firmware; reading it lets you confirm exactly which keywords a position-unit change affects.

Available on standalone controllers and Central-i masters running v5 firmware.

## How it works

`PosUnitGrp` is a read-only, non-axis array. The firmware fills it with the identities of the position-group member keywords; each element identifies one member keyword. The array is 1-indexed: element [1] is the first member and element [0] is reserved and not used.

The position group contains the following keywords:

| Index | Member keyword |
|---|---|
| 1 | Pos |
| 2 | PosErr |
| 3 | PosRef |
| 4 | MasterPos |
| 5 | IndexPos |
| 6 | ModRev |
| 7 | RevPLim |
| 8 | FwdPLim |
| 9 | MaxPosErr |
| 10 | InjectPosAmp |
| 11 | AbsTrgt |
| 12 | RelTrgt |
| 13 | SetPosition |
| 14 | PosBeforeMap |
| 15 | AccShapeDist |
| 16 | SchedulePos |
| 17 | InTargetTol |
| 18 | PosPosTh |
| 19 | CurrPosErrTh |
| 20 | SpeedChgPos |
| 21 | Targets |
| 22 | MaxPosErrOL |
| 23 | EncAbsVal |
| 24 | CurrPosTh |
| 25 | ModeSwitchPos |
| 26 | BuffPos |
| 27 | ForcePosErrTh |
| 28 | SpringPLow |
| 29 | SpringPHigh |
| 30 | RetractTarget |
| 31 | GantryFdbk |
| 32 | GantryOffset |
| 33 | FIFOPosTrgt |
| 34 | FIFOPosPosOf |
| 35 | DualEncSwapOn |
| 36 | DualEncRange |
| 37 | SpringTableGp |
| 38 | CompTbleGap |
| 39 | CompTbleInit |

The highest usable index is one less than the array size.

## Examples

```text
APosUnitGrp[1]      ; read the first member of the position unit group
APosUnitGrp[9]      ; read the member at index 9
```

## See also

- [00-overview](00-overview.md) — the Group / Factor / Unit model
- [PosUnitFct](PosUnitFct.md) — position scale factor
- [PosUnitUnt](PosUnitUnt.md) — position unit label
- [UserUnitsEn](UserUnitsEn.md) — master enable
- [VelUnitGrp](VelUnitGrp.md) · [AccUnitGrp](AccUnitGrp.md) · [FrcUnitGrp](FrcUnitGrp.md) — the other quantity groups
