---
keyword: ForceCmdCntr
summary: Time elapsed in force mode or in the active ForceCmdVal entry.
availability:
- controller
- ci-master
can_code: 574
attributes:
  access: rw
  scope: axis
  flash: false
  type: scalar
  array_size: 1
  data_type: int32
  ok_in_motion: true
  ok_motor_on: true
  units: scaling
  range:
  - 0
  - 2000000000
  default: 0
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
# ForceCmdCntr

> **AGM800-EC, AGD155-EC, AGD156-EC, AGD101-EC** — This keyword remains in milliseconds. These products convert at **16 samples/ms** (62.5 µs per sample), with integer rounding where required. The 16.384 samples/ms calculations below apply to 16,384 Hz products. Product-dependent raw sample limits and defaults must be read from the controller metadata. See [Timing and units at 16,000 Hz](../../01-system/03-timing/AGM800-EC-units.md).

Time elapsed in force mode or in the active ForceCmdVal entry.

## Overview

`ForceCmdCntr` is the time elapsed, in milliseconds, that drives the timing-table logic of force operation mode. Its meaning depends on [ForceCmdSrc](ForceCmdSrc.md):

1. If `ForceCmdSrc` = 0 (analog input): time elapsed under force operation mode.
2. If `ForceCmdSrc` = 1 or 2 (user-defined table): time elapsed under the existing [ForceCmdVal](ForceCmdVal.md) array entry. This resets to 0 when switching to the next `ForceCmdVal` entry.

`ForceCmdCntr` resets to 0 upon receipt of the [GoToForceMode](GoToForceMode.md) command, upon automatic condition switching, or upon a digital input switching to force operation mode. This means that when [OperationMode](../01-general-keywords/OperationMode.md) is assigned directly, the user can preset it to any initial value and start the timer from there.

> **Note:** The user can overwrite `ForceCmdCntr` at any time while in force operation mode.

## How it works

`ForceCmdCntr` is incremented once per control cycle and is compared against [ForceCmdHTime](ForceCmdHTime.md) to decide when to advance the table entry or exit force mode. For the table source ([ForceCmdSrc](ForceCmdSrc.md) = 1 or 2) it counts only while the force reference is holding at its target and is **held at 0 while the reference is still ramping** to the target, so it measures hold time only, not ramp time. For the analog source (`ForceCmdSrc` = 0) it increments every control cycle while in force mode whenever `ForceCmdHTime[1]` is greater than or equal to 0. The internal counter is clamped at 2,000,000,000 to prevent roll-over.

When the table index advances to a new entry the counter is cleared to 0; on the **last** entry it is left running so the user can read how long the axis has been holding the final value.

## Examples

```text
AForceCmdCntr       ; read elapsed time (ms)
AForceCmdCntr=0      ; restart the timer
```

### Edge cases

- **Wrong mode** ([OperationMode](../01-general-keywords/OperationMode.md) ≠ 4) — not advanced.
- **Sources 1/2 during ramp** — held at `0` while [ForceCmdSlope](ForceCmdSlope.md) is ramping; only starts counting once `ForceRef = ForceCmdVal[index]`.
- **Saturation** — clamped at `2 000 000 000` to avoid roll-over.
- **Clamped index (20)** — counter is left running, not reset.
- **Manual write** — allowed while in force mode; can restart a hold or short-circuit a long hold.
- **GoToForceMode** — resets the counter to `0`; direct `OperationMode = 4` does not.
- **Save** — not flash-saveable.

## See also

- [ForceCmdHTime](ForceCmdHTime.md) — holding time compared against this counter
- [ForceCmdIndex](ForceCmdIndex.md) — active table entry
- [GoToForceMode](GoToForceMode.md) — resets this counter on entry
