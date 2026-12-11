---
keyword: SettleStat
summary: Bit-mapped settling state of the always-on window and post-motion windows A, B and C.
availability:
- controller
- ci-master
can_code: 977
attributes:
  access: ro
  scope: axis
  flash: false
  type: scalar
  array_size: 1
  data_type: int32
  ok_in_motion: true
  ok_motor_on: true
  units: none
  range:
  - 0
  - 127
  default: 0
  scaling: 1.0
  implemented: final
overrides: {}
last_updated: '2026-12-09'
doc_revision: '2026.12'
---
# SettleStat

Bit-mapped settling state of the always-on window and post-motion windows A, B and C.

## Overview

`SettleStat` judges several position windows at the same time, each with its own tolerance ([SettleTol](SettleTol.md)) and dwell time ([SettleTime](SettleTime.md)). It is read-only and sits beside [InTargetStat](InTargetStat.md), which keeps its own meaning and its own [InTargetTol](InTargetTol.md)/[InTargetTime](InTargetTime.md).

| Bit | Value | Meaning |
|----|----|----|
| 0 | 1 | Always-on window: `\|PosErr\| ≤ SettleTol[4]` for at least `SettleTime[4]`. Judged in and out of motion. |
| 1 | 2 | Window A, latched |
| 2 | 4 | Window A, unlatched |
| 3 | 8 | Window B, latched |
| 4 | 16 | Window B, unlatched |
| 5 | 32 | Window C, latched |
| 6 | 64 | Window C, unlatched |

## How it works

Every control cycle, after the profiler, each window compares [PosErr](../01-kinematics-status/PosErr.md) with its tolerance. While the error is inside, a dwell counter counts up; when it leaves, the counter goes back to 0. A bit is set once the counter reaches the window's `SettleTime`.

- **Latched** (bits 1, 3, 5): once set, stays set even if the error leaves the window. Cleared when the next motion starts.
- **Unlatched** (bits 2, 4, 6): cleared as soon as the error leaves the window, set again after a new full dwell.
- Windows A, B and C are judged only while no motion runs (`InTargetStat` ≠ 2). When a motion starts, bits 1–6 are cleared. They are also judged after motor on, before the first motion.
- The always-on window (bit 0) is judged all the time, including during motion.
- Only position/velocity control is judged. With the motor off, or in current/force control ([OperationMode](../../08-axis-operation/01-general-keywords/OperationMode.md) `= 0` or `1`), `SettleStat = 0`.

The times at which each window was entered are reported in [SettleMeas](SettleMeas.md).

## Examples

```text
ASettleTol[1]=300   ; window A
ASettleTol[2]=100   ; window B
ASettleTol[3]=30    ; window C
ASettleTol[4]=1000  ; always-on window
ASettleTime[1]=2    ; A must hold 2 ms
AAbsTrgt=20000
ABegin
ASettleStat         ; e.g. 63 = always-on + A, B, C latched + A, B unlatched (C left its window)
```

### Edge cases

- **Motor off:** `SettleStat = 0`.
- **Current/force control:** `SettleStat = 0`; use [InTargetStat](InTargetStat.md) with [InTargetVelTh](InTargetVelTh.md).
- **Repetitive motion:** windows A–C are judged in the dwell between repetitions and cleared when the next repetition starts.
- **Simulation mode (`MotorType` = 5):** `PosErr` is zero, so every window is satisfied.

## See also

- [SettleTol](SettleTol.md) — window tolerances
- [SettleTime](SettleTime.md) — dwell time per window
- [SettleMeas](SettleMeas.md) — settle times per window
- [InTargetStat](InTargetStat.md) — single-window settling state, unchanged
