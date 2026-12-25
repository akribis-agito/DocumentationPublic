---
keyword: FricVBandNeg
summary: Zero-crossing band on the negative side, in counts/s.
availability:
- ci-master
can_code: 931
attributes:
  access: rw
  scope: axis
  flash: true
  type: scalar
  array_size: 1
  data_type: int64
  ok_in_motion: true
  ok_motor_on: true
  units: user
  range:
  - 0
  - 20000000000
  default: 0
  scaling: 1.0
  implemented: final
overrides: {}
last_updated: '2026-12-16'
doc_revision: '2026.12'
---
# FricVBandNeg

Zero-crossing band on the negative side, in counts/s.

## Overview

`FricVBandNeg` sets how far into the negative side the velocity must go before the friction stage gives the full level. It is in counts/s and is entered as a positive number. Available on AGM800 and AGM800-EC (central-i v5).

## How it works

Near zero velocity the direction of travel is uncertain, and this band says how the stage handles it:

| Method | Use of `FricVBandNeg` |
|---|---|
| 1 (Stribeck) | Width of the smooth (tanh) build-up through zero |
| 2 (linear) | Width of the ramp from 0 to the Coulomb level |
| 3 (hysteresis) | Velocity at which the level switches to the negative side |
| 4 (play) | Width of the ramp that leads to the negative-side level |
| Quadrant switching | Dead band: no kick until the velocity leaves the band |

LuGre (method 5) does not use the band; it uses [FricVStribNeg](FricVStribNeg.md). A band of 0 means "switch at zero velocity".

## Examples

```text
AFricVBandNeg=200      ; full level once the velocity passes 200 counts/s
```

## See also

- [FricVBandPos](FricVBandPos.md) — band on the other side
- [FricVStribNeg](FricVStribNeg.md) — Stribeck velocity (a different thing)
- [Friction feedforward](00-overview.md)
