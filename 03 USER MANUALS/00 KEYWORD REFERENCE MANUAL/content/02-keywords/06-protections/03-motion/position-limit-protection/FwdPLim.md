---
keyword: FwdPLim
summary: Forward software travel limit; reference position is capped here.
availability:
- controller
- ci-master
can_code: 83
attributes:
  access: rw
  scope: axis
  flash: true
  type: scalar
  array_size: 1
  data_type: int32
  ok_in_motion: false
  ok_motor_on: true
  units: user
  range:
  - -2147483648
  - 2147483647
  default: 2000000000
  scaling: 1.0
  implemented: final
overrides:
  ci-master:
    data_type: int64
    range:
    - -562949953421312
    - 562949953421311
  agm800-ec:
    range:
    - -576460752303424
    - 576460752303423
last_updated: '2026-12-18'
doc_revision: '2026.12'
---
# FwdPLim

Forward software travel limit; reference position is capped here.

## Overview

`FwdPLim` is the forward (positive) software travel limit, in counts. It is the upper bound of the legal travel range; `RevPLim` is the lower bound. The reference position is never allowed to pass `FwdPLim` in the forward direction, and a motion that would carry the axis past it is either rejected at `Begin` or decelerated to a stop at the limit.

Unlike the hardware limit switches reported by `LimitsStat` (which are physical inputs), `FwdPLim`/`RevPLim` are firmware-computed boundaries acting on the position reference. The value is held in flash and cannot be changed while the axis is in motion.

## How it works

![Velocity-vs-position sketch: inside the legal travel band the profiled Vel runs at the commanded value, then the pre-emptive distance-to-stop clamp curves it down to zero exactly at FwdPLim](soft-limit-decel.svg)

The profiler enforces the forward limit in several layered ways:

**1. Pre-emptive braking (planned stop at the limit).** When a point-to-point / jog profile is running, the profiler continuously computes the maximum velocity from which it could still stop exactly at `FwdPLim` using the active deceleration, via a square-root distance-to-stop formula:

```text
DecelerationSpeed = -Decel·T + sqrt(Decel²·T² + 2·Decel·(FwdPLim - PosRef))
```

where `T` is the control period (1/16,384 s on most products, 1/16,000 s on AGM800-EC, AGD155-EC, AGD156-EC and AGD101-EC) and the distance `FwdPLim - PosRef` is in counts, including the fractional part of the reference. If the profiled velocity exceeds `DecelerationSpeed`, it is clamped to it, so the axis ramps down and arrives at `FwdPLim` at zero speed rather than overshooting.

**2. Stop request when the reference crosses the limit.** If the shaped/filtered reference does pass `FwdPLim` while moving forward, the profiler raises a stop request in [MotionStat](../../../10-motion/05-motion-status/MotionStat.md) and records [MotionReason](../../../10-motion/05-motion-status/MotionReason.md) = 7 (motion ended at the forward software limit). When that reason is active, the stop uses the emergency deceleration `EmrgDec` rather than the normal `Decel`.

**3. Hard clamp of the reference.** In multiple profiler modes the position reference and the absolute target are hard-clamped so they can never exceed `FwdPLim`. The same hard clamp is also applied in the buffered/streaming (FIFO) motion path.

**4. Begin-time rejection.** A motion cannot be started in the "outside the limits, pointing further out" case: if the position reference is already beyond `FwdPLim`/`RevPLim` and the motion mode is not one of the direct/jog modes that can drive back inside, `Begin` is rejected (the axis cannot start a motion while outside the position limits).

**Direction gating — moving away from a limit is always allowed.** The forward checks (both the software limit, comparing the shaped/filtered commanded position reference against `FwdPLim`, and the hardware FLS test) only run while the profiled velocity is positive; the reverse checks (against `RevPLim`, and the hardware RLS test) only run while it is negative. Because the limit check is gated by the velocity sign, an axis already sitting on an active limit can be driven *away* from it — a reverse move off `FwdPLim`, or a forward move off `RevPLim` — without re-raising the stop request or re-writing [MotionReason](../../../10-motion/05-motion-status/MotionReason.md). Only motion *toward* the limit it is on is stopped.

| MotionReason | Meaning |
|--------------|---------|
| 7 | Motion stopped at the forward software limit |
| 6 | Motion stopped at the reverse software limit |

### Live status vs. stop reason

Beyond the one-shot [MotionReason](../../../10-motion/05-motion-status/MotionReason.md) 6/7 logged at the stop event, the controller also reports a continuous, pollable flag in [StatReg](../../../07-status-and-faults/StatReg.md): bit 20 is set whenever the shaped/filtered position reference is past `FwdPLim` and bit 19 whenever it is below `RevPLim` (both cleared otherwise, re-evaluated every control cycle). These are status only and raise no [ConFlt](../../../07-status-and-faults/ConFlt.md). See [StatReg](../../../07-status-and-faults/StatReg.md) bits 19/20.

### Data type by version

On central-i v5 the limit is stored as a 64-bit position, extending the usable travel range well beyond the 32-bit range used on standalone v5 and v4 (see the frontmatter `range` override). The braking and clamping logic is otherwise identical.

### Edge cases

- **Motor off:** the profiler is not running, so no pre-emptive braking occurs. The hard clamp on the position reference and the `Begin`-time rejection are still active when motion is later started.
- **Mode dependency:** the pre-emptive braking and stop-request mechanisms apply to indirect/profiled motion modes (Jog, PTP, etc.). Direct streaming modes (e.g. pulse-and-direction direct) drive the reference outside the profiler — the hard clamp still pins it to `FwdPLim`, but you do not get a pre-emptive ramp.
- **Limit not reached but reference past it:** the hard clamp applies on every cycle, so the reference position cannot exceed `FwdPLim` even if the profiler is misconfigured.
- **No fault raised:** position-limit braking is a controlled deceleration; it does **not** raise a [ConFlt](../../../07-status-and-faults/ConFlt.md) and does not interact with [ProtectMask](../../01-general-protection/ProtectMask.md). The cause appears in [MotionReason](../../../10-motion/05-motion-status/MotionReason.md) only.
- **Cannot change while in motion:** `FwdPLim` is gated `ok_in_motion: false` — writes are rejected during motion.
- **Range overflow:** the keyword range is `−2147483648…2147483647` on a drive. On a Central-i master it is `−562949953421312…562949953421311` (±2^49 counts), and on AGM800-EC `−576460752303424…576460752303423`: the largest position the 64-bit reference holds at the control rate.

## Examples

```text
AFwdPLim[1]=1000000    ; forward soft limit (counts)
AFwdPLim[1]            ; read back the forward soft limit
```

### Walk-through: confirm a forward soft-limit trip

To validate that the forward software limit is actually enforced, drive a jog past it and inspect the stop reason:

```text
AFwdPLim[1]=100000    ; set the forward soft limit
AMotionMode=0         ; jog
ASpeed=50000          ; positive sign drives toward FwdPLim
ABegin                ; jog forward
```

The profiler's pre-emptive braking decelerates the axis so the reference arrives at `100000` at zero speed. Once stopped, inspect:

```text
AMotionStat                   ; expect 0 (motion ended)
AMotionReason                 ; expect 7 (forward software limit)
ALimitsStat                   ; expect 0 (no hardware switch active)
APosRef                       ; clamped at FwdPLim (100000)
```

If `MotionReason` reports `5` (forward limit switch) instead of `7`, an external FLS engaged first — check [LimitsStat](LimitsStat.md) bit 1. The stop in either case used [EmrgDec](../../../10-motion/03-kinematics-configuration/EmrgDec.md), not the normal `Decel`.

## See also

- [RevPLim](RevPLim.md) — reverse software travel limit (lower bound of the same range)
- [LimitsStat](LimitsStat.md) — hardware limit-switch status (physical RLS/FLS inputs)
- [MotionStat](../../../10-motion/05-motion-status/MotionStat.md) — carries the stop-request bit set when the limit is hit
- [MotionReason](../../../10-motion/05-motion-status/MotionReason.md) — records reason code 7 when motion ends here
- [EmrgDec](../../../10-motion/03-kinematics-configuration/EmrgDec.md) — emergency rate used by this stop (not the normal `Decel`)
- [Decel](../../../10-motion/03-kinematics-configuration/Decel.md) — the rate used by pre-emptive braking before the limit is reached
