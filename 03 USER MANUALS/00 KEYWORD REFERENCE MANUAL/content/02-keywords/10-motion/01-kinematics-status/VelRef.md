---
keyword: VelRef
summary: Velocity-loop reference/input (position-controller output plus velocity reference).
availability:
- controller
- ci-master
can_code: 25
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
  - -1300000000
  - 1300000000
  default: 0
  scaling: 1.0
  implemented: final
overrides:
  ci-master:
    data_type: int64
    range:
    - -20000000000
    - 20000000000
  agd155-ec:
    units: scaling
    scaling: 1.024
  agd155-ec-var34:
    units: scaling
    scaling: 1.024
  agd155-ec-var34-3:
    units: scaling
    scaling: 1.024
  agd156-ec:
    units: scaling
    scaling: 1.024
  agd101-ec-34a:
    units: scaling
    scaling: 1.024
  agd101-ec-17a:
    units: scaling
    scaling: 1.024
  agm800-ec:
    units: scaling
    scaling: 1.024
last_updated: '2026-11-30'
doc_revision: '2026.11'
---
# VelRef

> **AGM800-EC** — The keyword conversion uses the 16,000 Hz control rate and an internal-to-external factor of `1.024`. Reads divide by this factor; accepted writes multiply by it, with rounding for integer values. Embedded `UsrUnits`, `AuxUsrUnits` and `PDUsrUnits` ratios do not scale this keyword on AGM800-EC. User-unit descriptions below apply to products that use embedded scaling; use the EC conversion described here for AGM800-EC. See [AGM800-EC timing and units](../../01-system/03-timing/AGM800-EC-units.md).

Velocity-loop reference/input (position-controller output plus velocity reference).

## Overview

`VelRef` is the velocity-loop reference/input, in main user units per second. It is generally the sum of the position-controller output and the (scaled) velocity feed-forward, and it is the input to the velocity loop.

`VelRef` must not be confused with the velocity reference [dPosRef](dPosRef.md): `dPosRef` is the filtered derivative of the position reference, whereas `VelRef` also includes the position-controller output. The velocity error [VelErr](VelErr.md) is computed from `VelRef`. Its frontmatter range is narrower than ±2³¹ because it is hard-limited to ±[MaxVel](../../06-protections/03-motion/general-maximum-limits/MaxVel.md) (see below).

## How it works

`VelRef` is built only while the motor is on, commutation is done, the axis is not in simulation and the amplifier is not a position-drive. The construction proceeds in stages.

![VelRef assembly stages](velref-assembly.svg)

### 1. Position-controller output + velocity feed-forward

The base value is the position gain acting on [PosErr](PosErr.md) plus a velocity feed-forward term derived from [dPosRef](dPosRef.md):

$$
\text{VelRef} = \text{PosErr} \cdot \text{PosGain} + \frac{\text{dPosRef} \cdot \text{VelTrackFact}}{1024}
$$

In gantry mode the gantry position gain is used instead of [PosGain](../../11-control-tuning/03-position-control/PosGain.md). The product is computed in 64-bit and then clamped into the 32-bit range before being stored.

### 2. Dual-loop and operation-mode overrides

| Stage | Effect |
|-------|--------|
| Dual-loop on ([DualLoopOn](../../11-control-tuning/02-dual-loop-control/DualLoopOn.md) = 1) | `VelRef` is scaled by a command gain derived from [DualLoopFact](../../11-control-tuning/02-dual-loop-control/DualLoopFact.md) |
| Velocity operation mode | `VelRef` is replaced by the filtered analog velocity command |
| FIFO position tracking (e.g. EtherCAT CSP), in motion | A user position-tracking offset is added |

### 3. Injection

If [InjectPoint](../../13-injection/InjectPoint.md) targets the velocity reference, a test signal ([InjectType](../../13-injection/InjectType.md)) is either substituted for or added to `VelRef`:

| Inject type | Action on `VelRef` |
|-------------|--------------------|
| Sine direct | Replaces `VelRef` with an interpolated sine |
| Sine add | Adds the sine to the position-loop output |
| Square direct / add | Replaces / adds a square wave |
| PRBS direct / add | Replaces / adds a pseudo-random binary sequence (used for system identification) |

### 4. Saturation to MaxVel

Finally `VelRef` is hard-limited to ±[MaxVel](../../06-protections/03-motion/general-maximum-limits/MaxVel.md). On saturation the velocity-saturation bit of [StatReg](../../07-status-and-faults/StatReg.md) (bit 23) is set, along with the general "any saturation" flag. This clamp is why `VelRef` reports within ±1.3e9 rather than the full 32-bit range.

### Worked example

With `PosErr = 20`, `PosGain = 50`, `dPosRef = 100000` user units/s, `VelTrackFact = 1024` and `MaxVel = 1000000`, the construction is:

```text
PosErr * PosGain                       = 20 * 50           = 1000
dPosRef * VelTrackFact / 1024          = 100000 * 1024/1024 = 100000
VelRef (before clamp)                                       = 101000
VelRef (after MaxVel clamp)                                 = 101000  ; within ±MaxVel
```

If the same situation arose with `MaxVel = 50000`, the clamp would cap `VelRef = 50000` and bit 23 of `StatReg` (velocity saturation) would set on that cycle.

### Edge cases

- **Motor off / commutation not done / amplifier is a position-drive / simulation:** `VelRef` is not assembled this cycle — its previous value persists in memory but is not driven into the velocity loop.
- **Active fault:** the axis is disabled — `VelRef` is not assembled.
- **ModRev wrap:** `VelRef` is built from `PosErr` and `dPosRef`, both of which are preserved across the wrap, so `VelRef` is continuous across the wrap.
- **Out-of-range write:** `VelRef` is read-only.
- **Dual-loop:** the dual-loop command-gain scaling is applied to the assembled `VelRef` before the `MaxVel` clamp.
- **Gantry:** the gantry position gain replaces [PosGain](../../11-control-tuning/03-position-control/PosGain.md) in step 1; the rest of the pipeline is per-axis.
- **Saturation:** the `MaxVel` clamp also sets [StatReg](../../07-status-and-faults/StatReg.md) bit 23 and the general "any saturation" flag — useful to flag tuning issues even when no fault is generated.

## Examples

```text
AVelRef             ; read the velocity-loop reference
```

## Changes between versions

In **v5 (central-i)** `VelRef` is a 64-bit value limited to ±`MaxVel`, and the position-controller output that feeds it includes an optional **position-integral** term ([PosKi](../../11-control-tuning/03-position-control/PosKi.md)) and a position-error filter in addition to the proportional gain — so v5 `VelRef` is a PI(+filter)+FFW output, whereas v4 is P+FFW. The dual-loop, operation-mode, FIFO-offset, injection and `MaxVel`-saturation stages are unchanged. Standalone v5 uses signed 32-bit integers for `VelRef`.

## See also

- [dPosRef](dPosRef.md) — velocity feed-forward source (a different signal)
- [VelErr](VelErr.md) — velocity error (`VelRef − Vel[1]`)
- [Vel](Vel.md) — feedback velocity array
- [PosErr](PosErr.md) / [PosGain](../../11-control-tuning/03-position-control/PosGain.md) — position-controller inputs
- [VelTrackFact](../../11-control-tuning/04-velocity-control/VelTrackFact.md) — velocity feed-forward gain
- [MaxVel](../../06-protections/03-motion/general-maximum-limits/MaxVel.md) — saturation limit
- [StatReg](../../07-status-and-faults/StatReg.md) — bit 23 (velocity saturation) flags clamping against `MaxVel`
- [DualLoopFact](../../11-control-tuning/02-dual-loop-control/DualLoopFact.md) — dual-loop command scaling
