---
keyword: JerkInAcc
summary: Jerk applied during the acceleration phase of a third-order (infinite-snap) profile.
availability:
- controller
- ci-master
can_code: 565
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
# JerkInAcc

> **AGM800-EC** — The keyword conversion uses the 16,000 Hz control rate and an internal-to-external factor of `1.073741824`. Reads divide by this factor; accepted writes multiply by it, with rounding for integer values. Embedded `UsrUnits`, `AuxUsrUnits` and `PDUsrUnits` ratios do not scale this keyword on AGM800-EC. User-unit descriptions below apply to products that use embedded scaling; use the EC conversion described here for AGM800-EC. See [AGM800-EC timing and units](../../01-system/03-timing/AGM800-EC-units.md).

Jerk applied during the acceleration phase of a third-order (infinite-snap) profile.

## Overview

`JerkInAcc` is the jerk constraint applied during the **acceleration** phase of the third-order trajectory profiler, used when [JerkMode](../02-motion-configuration/JerkMode.md) = 1. Unlike the second-order [Jerk](Jerk.md) (a moving-average exponent), `JerkInAcc` is a genuine jerk limit: it bounds how fast the acceleration itself may rise to and fall from the peak [Accel](Accel.md) during a move, rounding the corners of the acceleration ramp. Its deceleration-phase counterpart is [JerkInDec](JerkInDec.md). It is read/write, axis-scoped, saved to flash, and can be changed at any time, including during motion.

This third-order ("infinite-snap") profiler is a structured, segment-based generator built around the double-S velocity profile. `JerkInAcc` is only consulted when `JerkMode = 1`; in the default second-order mode it has no effect.

## How it works

When `JerkMode = 1`, the profiler runs the structured jerk profiler each cycle, using `JerkInAcc` (and `JerkInDec`) as the jerk constraints alongside the [Speed](Speed.md), [Accel](Accel.md) and [Decel](Decel.md) limits. The profiler advances through a fixed sequence of segments, and `JerkInAcc` is the magnitude of the jerk applied in the positive- and negative-jerk acceleration segments. It shapes the leading half of the move:

| Segment | Jerk used |
|---------|-----------|
| Acceleration, jerk-up | `+JerkInAcc` — acceleration rises toward `Accel` |
| Acceleration, constant | 0 — acceleration held at `Accel` |
| Acceleration, jerk-down | `−JerkInAcc` — acceleration falls back to 0 at cruise |

A larger `JerkInAcc` makes acceleration reach the `Accel` limit faster (sharper, shorter S transition); a smaller value spreads the transition over more time for gentler motion.

![Third-order velocity and acceleration profile segments](jerkinacc-segments.svg)

### Internal jerk ceiling

Before the profiler uses `JerkInAcc`, the acceleration-phase jerk is clamped so the acceleration cannot overshoot the [Accel](Accel.md) limit within a single control cycle. The effective jerk is capped at

$$
\dot{a}_{\max} = \tfrac{1}{2}\,\text{Accel}\cdot f_s
$$

where $f_s$ is the control-loop sample rate. At this ceiling the time to ramp acceleration from 0 to `Accel` is $\text{Accel}/\dot a_{\max} = 2/f_s$, i.e. about two control cycles. Requesting a `JerkInAcc` above the ceiling therefore has no further effect on the jerk-up/jerk-down ramp duration — the ramp is already as short as the discrete update rate allows. The ceiling is recomputed from the current `Accel` whenever the profiler is (re)initialized, including the on-the-fly recompute triggered when `JerkInAcc`, `Accel` or `Speed` change.

### Units and internal scaling (v4)

On v4 `JerkInAcc` is a dimensionless integer with range 100–1,000,000,000 (default 1,000,000). The controller multiplies the value by a fixed factor of 1000 before applying it in the profiler, so the effective jerk constraint in counts/s³ is:

$$
\text{jerk}_{\text{acc}} = \text{JerkInAcc} \cdot 1000
$$

### Emergency stops

The third-order profiler is bypassed for limit-switch, software-limit and controlled-stop-input stops: those force the internal jerk mode OFF and decelerate with [EmrgDec](EmrgDec.md) without jerk shaping, so `JerkInAcc` does not apply to such a stop. [Abort](../04-motion-command/Abort.md) does not ramp at all and is also unaffected by `JerkInAcc`.

### Edge cases

- **Motor off:** value is held; profiler does not run.
- **Out-of-range write:** the parameter system clamps to `100`–`1,000,000,000`; values outside are rejected.
- **Simulation mode (`MotorType` = 5):** unchanged.
- **ModRev wrap:** the third-order profiler tracks the wrap through its internal state; the jerk constraint is unaffected.
- **Active fault:** the axis is disabled; on re-enable and next `Begin`, `JerkInAcc` is re-read.
- **Other motion modes:** consumed by the structured jerk profiler in the profiled point-to-point family — PTP (`MotionMode = 1`), repetitive PTP (`MotionMode = 2`) and the joystick-position direct/indirect modes (`MotionMode = 12 / 13`) — when [JerkMode](../02-motion-configuration/JerkMode.md) = 1. Jog (`MotionMode = 0`), the velocity/joystick-velocity modes and the position-direct (`P`/`D`) modes that drive position commands without the profiler all ignore it.
- **Live change in motion:** allowed while the axis is still accelerating, cruising or slowing to a lower Speed: when the profiler detects a changed `JerkInAcc` (or `JerkInDec`, `Speed`, `Accel`, `Decel`) it re-plans from the current state that same cycle. Once the axis has begun its final deceleration to the target, a change to any of these is ignored until the move ends or a new target position is commanded (a new target re-plans the move; the changed values apply once it is accelerating or cruising again). A `Stop` issued once the final deceleration to the target has begun does not shorten the move: it runs on to its target. For point-to-point moves v4 and v5 behave the same.

## Examples

```text
AJerkInAcc=2000000   ; acceleration-phase jerk (× 1000 internally on v4)
AJerkInAcc           ; read current value
```

`JerkInAcc` only affects motion when [JerkMode](../02-motion-configuration/JerkMode.md) = 1.

## Changes between versions

| | v4 (standalone & central-i) | v5 (central-i) |
|---|---|---|
| Command code | 720 | 565 |
| Data type | 32-bit integer | float |
| Units | none, value × 1000 internally | user units (jerk in user units/s³, used directly) |

In **v5** `JerkInAcc` is a floating-point value expressed directly in user jerk units and passed to the same structured profiler without the ×1000 factor. In v5, jerk-limited motion is available on Central-i and standalone products except the AGD301-ET variants.

## See also

- [JerkInDec](JerkInDec.md) — jerk during the deceleration phase
- [Jerk](Jerk.md) — second-order S-curve setting (different mechanism)
- [JerkMode](../02-motion-configuration/JerkMode.md) — must be 1 for `JerkInAcc` to apply
- [Accel](Accel.md) — peak acceleration the jerk ramps to
- [EmrgDec](EmrgDec.md) — emergency stops bypass the jerk profiler
