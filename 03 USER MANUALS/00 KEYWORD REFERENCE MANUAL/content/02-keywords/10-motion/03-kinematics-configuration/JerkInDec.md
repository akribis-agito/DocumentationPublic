---
keyword: JerkInDec
summary: Jerk applied during the deceleration phase of a third-order (infinite-snap) profile.
availability:
- controller
- ci-master
can_code: 566
attributes:
  access: rw
  scope: axis
  flash: true
  type: scalar
  array_size: 1
  data_type: float32
  ok_in_motion: true
  ok_motor_on: true
  units: user
  range:
  - 10000.0
  - 1.0e+20
  default: 100000000.0
  scaling: 1.0
  implemented: final
overrides:
  agd155-ec:
    units: scaling
    scaling: 1.073741824
  agd155-ec-var34:
    units: scaling
    scaling: 1.073741824
  agd155-ec-var34-3:
    units: scaling
    scaling: 1.073741824
  agd156-ec:
    units: scaling
    scaling: 1.073741824
  agd101-ec-34a:
    units: scaling
    scaling: 1.073741824
  agd101-ec-17a:
    units: scaling
    scaling: 1.073741824
  agm800-ec:
    units: scaling
    scaling: 1.073741824
last_updated: '2026-11-30'
doc_revision: '2026.11'
---
# JerkInDec

> **AGM800-EC** — The keyword conversion uses the 16,000 Hz control rate and an internal-to-external factor of `1.073741824`. Reads divide by this factor; accepted writes multiply by it, with rounding for integer values. Embedded `UsrUnits`, `AuxUsrUnits` and `PDUsrUnits` ratios do not scale this keyword on AGM800-EC. User-unit descriptions below apply to products that use embedded scaling; use the EC conversion described here for AGM800-EC. See [AGM800-EC timing and units](../../01-system/03-timing/AGM800-EC-units.md).

Jerk applied during the deceleration phase of a third-order (infinite-snap) profile.

## Overview

`JerkInDec` is the jerk constraint applied during the **deceleration** phase of the third-order trajectory profiler, used when [JerkMode](../02-motion-configuration/JerkMode.md) = 1. It is the deceleration-side counterpart of [JerkInAcc](JerkInAcc.md): it bounds how fast the deceleration may rise to and fall from the peak [Decel](Decel.md), rounding the corners of the braking ramp so the axis comes to rest smoothly. It is read/write, axis-scoped, saved to flash, and can be changed at any time, including during motion. With [JerkMode](../02-motion-configuration/JerkMode.md) = 1, a change made once the final deceleration to the target has begun is ignored until the move ends or a new target position is commanded.

Like `JerkInAcc`, this is a genuine jerk limit (not the moving-average exponent that the second-order [Jerk](Jerk.md) controls), and it is only consulted when `JerkMode = 1`.

## How it works

When `JerkMode = 1`, the profiler uses `JerkInDec` in the structured jerk profiler each cycle. It is the jerk magnitude used in the deceleration segments that bracket a constant-deceleration phase, and it also governs the controlled decel-to-cruise transition when the axis must slow to a lower target speed:

| Segment | Jerk used |
|---------|-----------|
| Cruise (constant velocity) | 0 — velocity held at `Speed` |
| Decelerate-to-speed | `±JerkInDec` — slow to a lower target `Speed` |
| Deceleration, jerk-up | `−JerkInDec` — deceleration rises toward `Decel` |
| Deceleration, constant | 0 — deceleration held at `Decel` |
| Deceleration, jerk-down | `+JerkInDec` — deceleration falls back to 0 at the target |

The decelerate-to-speed segment runs whenever the current velocity is more than 0.1% above the (possibly lowered) `Speed` target while the move is still short of its deceleration point: the profiler applies `−JerkInDec` to shed acceleration, then `+JerkInDec` to level off at the new cruise speed, before returning to a zero-jerk cruise segment. A larger `JerkInDec` reaches the `Decel` limit faster (sharper, shorter braking transition); a smaller value spreads it over more time for a gentler stop.

![Third-order velocity and acceleration profile segments](jerkinacc-segments.svg)

### Internal jerk ceiling

As with the acceleration phase, the deceleration-phase jerk is clamped before use so deceleration cannot overshoot the [Decel](Decel.md) limit within a single control cycle. The effective jerk is capped at

$$
\dot{a}_{\max}^{\,\text{dec}} = \tfrac{1}{2}\,\lvert\text{Decel}\rvert\cdot f_s
$$

where $f_s$ is the control-loop sample rate. At the ceiling, deceleration ramps from 0 to `Decel` in about two control cycles, so a `JerkInDec` set above the ceiling has no further effect on the braking ramp duration.

### Units and internal scaling (v4)

On v4 `JerkInDec` is a dimensionless integer with range 100–1,000,000,000 (default 1,000,000). The controller multiplies it by a fixed factor of 1000 before use, so the effective jerk constraint in counts/s³ is:

$$
\text{jerk}_{\text{dec}} = \text{JerkInDec} \cdot 1000
$$

### Emergency stops

`JerkInDec` does not shape an emergency stop: limit-switch (RLS/FLS), software-limit and controlled-stop-input halts force the internal jerk mode OFF and brake with [EmrgDec](EmrgDec.md) directly, without jerk limiting. [Abort](../04-motion-command/Abort.md) does not ramp at all and is also unaffected by `JerkInDec`.

### Edge cases

- **Motor off:** value is held; profiler does not run.
- **Out-of-range write:** a value outside `100`–`1,000,000,000` is rejected with an out-of-range error and the stored value is left unchanged (it is not clamped).
- **Simulation mode (`MotorType` = 5):** unchanged.
- **ModRev wrap:** the third-order profiler tracks the wrap through its internal state; the jerk constraint is unaffected.
- **Active fault:** the axis is disabled; on re-enable and next `Begin`, `JerkInDec` is re-read.
- **Other motion modes:** consumed only by the structured jerk profiler under PTP / repetitive PTP with [JerkMode](../02-motion-configuration/JerkMode.md) = 1. Jog, indirect modes, and direct modes ignore it.
- **Live change in motion:** as for [JerkInAcc](JerkInAcc.md): while the axis is still accelerating, cruising or slowing to a lower Speed, a changed `JerkInDec` (or `JerkInAcc`, `Speed`, `Accel`, `Decel`) re-plans the move from the current state that same cycle; once the axis has begun its final deceleration to the target, the change is ignored until the move ends or a new target position is commanded.

## Examples

```text
AJerkInDec=2000000   ; deceleration-phase jerk (× 1000 internally on v4)
AJerkInDec           ; read current value
```

`JerkInDec` only affects motion when [JerkMode](../02-motion-configuration/JerkMode.md) = 1.

## Changes between versions

| | v4 (standalone & central-i) | v5 (central-i) |
|---|---|---|
| Command code | 721 | 566 |
| Data type | 32-bit integer | float |
| Units | none, value × 1000 internally | user units (jerk in user units/s³, used directly) |

In **v5** `JerkInDec` is a floating-point value in user jerk units, passed to the same structured profiler without the ×1000 factor. In v5, jerk-limited motion is available on Central-i and standalone products except the AGD301-ET variants.

## See also

- [JerkInAcc](JerkInAcc.md) — jerk during the acceleration phase
- [Jerk](Jerk.md) — second-order S-curve setting (different mechanism)
- [JerkMode](../02-motion-configuration/JerkMode.md) — must be 1 for `JerkInDec` to apply
- [Decel](Decel.md) — peak deceleration the jerk ramps to
- [EmrgDec](EmrgDec.md) — emergency stops bypass the jerk profiler
