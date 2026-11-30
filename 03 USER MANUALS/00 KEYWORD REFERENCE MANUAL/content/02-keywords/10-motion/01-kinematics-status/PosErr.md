---
keyword: PosErr
summary: Position error (reference minus feedback), used for control and protection.
availability:
- controller
- ci-master
can_code: 18
attributes:
  access: ro
  scope: axis
  flash: false
  type: scalar
  array_size: 1
  data_type: int32
  ok_in_motion: true
  ok_motor_on: true
  units: user
  range:
  - -2147483648
  - 2147483647
  default: 0
  scaling: 1.0
  implemented: final
overrides: {}
last_updated: '2026-11-30'
doc_revision: '2026.11'
---
# PosErr

Position error (reference minus feedback), used for control and protection.

## Overview

`PosErr` reports the error between the position reference and the position feedback, in main user units. It is the primary position-loop control and protection signal, and the settling check that drives [InTargetStat](../05-motion-status/InTargetStat.md) compares `abs(PosErr)` against [InTargetTol](../05-motion-status/InTargetTol.md).

`PosErr` is only reported when the axis is enabled (motor on, commutation done) and in a position operation mode that is not open-loop; otherwise it is forced to `0`. It then drives the position controller, the high-position-error protection, settling/in-target, homing and operation-mode switching.

![PosErr sign convention](poserr-sign.svg)

### Sign convention

`PosErr` is **reference minus feedback**. A positive value means the reference is ahead of where the load actually is (the axis is lagging the command); a negative value means the load has gone past the commanded reference (overshoot, or being externally pushed forward). The controller drives a positive `PosErr` with a positive velocity reference, so the sign of `PosErr` is also the sign of the corrective motion the loop will apply.

A worked example: with `PosRef = 10000` and `Pos = 9985`, `PosErr = +15` user units, the loop adds `15 × PosGain` to the velocity reference to close the gap. With `Pos = 10003`, `PosErr = -3`, the loop pulls back by `3 × PosGain`.

## How it works

Each control cycle `PosErr` is computed from the post-processed (shaped+filtered) reference minus the feedback:

1. Under individual (non-gantry) mode:

$$
\text{PosErr} = \text{PosRef} - \text{Pos}
$$

2. Under gantry mode (axes A/B with gantry on):

$$
\text{PosErr} = \text{PosRef} - \text{GantryFdbk}
$$

### When it is forced to zero

`PosErr` is set to `0` when any of the following hold, so a meaningless error is never fed to the loop or the protection:

| Condition | Reason |
|-----------|--------|
| Motor off / commutation not done / amplifier is a position-drive | The position loop is not running this cycle. |
| `MotorType` = stepper open-loop (value 6) | Open-loop steppers have no position feedback loop. |
| [OperationMode](../../08-axis-operation/01-general-keywords/OperationMode.md) ≠ position control, and force-over-PIV is off | Velocity/current/force modes do not close the position loop. |
| Simulation (`MotorType` = 5) | The position loop is bypassed; `Pos` is forced to follow `PosRef`, so the reported error stays at its last value (zero from enable). |

### High position-error protection

After computing `PosErr` the controller checks its magnitude against [MaxPosErr](../../06-protections/03-motion/general-maximum-limits/MaxPosErr.md); on exceedance it disables the axis and [ConFlt](../../07-status-and-faults/ConFlt.md) shows fault code 1020 (position error exceeds limit). The threshold used is [MaxPosErrOL](../../06-protections/03-motion/general-maximum-limits/MaxPosErrOL.md) instead when the relevant `MaxErrStat` bit indicates open-loop, and in that case the fault reported is code 1055 (position error exceeds limit in open-loop) rather than 1020. Otherwise `PosErr` is multiplied by the position gain ([PosGain](../../11-control-tuning/03-position-control/PosGain.md)) to form the velocity-loop reference [VelRef](VelRef.md).

### Edge cases

- **Motor off:** the controller forces [PosRef](PosRef.md) = [Pos](Pos.md), and `PosErr` is forced to `0` by the conditions above; no enable transient is produced.
- **Simulation mode (`MotorType` = 5):** the position loop is bypassed and `Pos` is driven to follow `PosRef`, so the reported `PosErr` is `0`.
- **ModRev wrap:** the wrap shifts `Pos`, `PosRef` and the shaped-filtered reference together by `ModRev` in the same cycle, so `PosErr` is preserved through the wrap (no spurious error spike).
- **Active fault:** the axis is disabled — `PosErr` is forced to `0`; check [ConFlt](../../07-status-and-faults/ConFlt.md) snapshot fields to recover the value at the moment of trip.
- **Dual-loop:** in pseudo dual-loop, `Pos` is the scaled auxiliary, so `PosErr` measures the load-side error. In true dual-loop the position loop closes on the main encoder; the auxiliary feeds only the velocity loop.
- **Gantry:** as shown above, `PosErr = PosRef − GantryFdbk` for axes A/B with gantry on, so the position loop closes on the common-mode.
- **Out-of-range write:** `PosErr` is read-only — writes are rejected by the parameter system.

## Examples

```text
APosErr             ; read the current position error
```

## Changes between versions

In **v4** `PosErr` feeds a pure-proportional position controller (`VelRef = PosGain·PosErr + velocity FFW`). In **v5 (central-i)** the same `PosErr` is first passed through an optional second-order position filter and can drive a **position integral** term ([PosKi](../../11-control-tuning/03-position-control/PosKi.md)) in addition to the proportional gain, and the surrounding signals ([Pos](Pos.md), [VelRef](VelRef.md)) are 64-bit. `PosErr` itself is still reported as a 32-bit value in v5 (no range override in the frontmatter). Standalone v5 uses signed 32-bit integers for `PosErr`.

## See also

- [PosRef](PosRef.md) — position reference (the minuend)
- [Pos](Pos.md) — position feedback (the subtrahend in non-gantry mode)
- [GantryFdbk](../../12-gantry-control/02-gantry-kinematic-feedback/GantryFdbk.md) — common-mode feedback used in gantry mode
- [PosGain](../../11-control-tuning/03-position-control/PosGain.md) — proportional gain that scales `PosErr` into the velocity reference
- [MaxPosErr](../../06-protections/03-motion/general-maximum-limits/MaxPosErr.md) — error threshold that disables the axis (closed loop)
- [MaxPosErrOL](../../06-protections/03-motion/general-maximum-limits/MaxPosErrOL.md) — open-loop equivalent of the trip
- [VelRef](VelRef.md) — velocity-loop reference produced from `PosErr`
- [InTargetTol](../05-motion-status/InTargetTol.md) — settling window compared against `PosErr`
- [StatReg](../../07-status-and-faults/StatReg.md) — bit 23 (velocity saturation) commonly accompanies a large `PosErr`
