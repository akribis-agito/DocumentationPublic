---
keyword: FricIStatPos
summary: Breakaway (static) friction level for the positive direction, in mA.
availability:
- ci-master
can_code: 933
attributes:
  access: rw
  scope: axis
  flash: true
  type: scalar
  array_size: 1
  data_type: float32
  ok_in_motion: true
  ok_motor_on: true
  units: none
  range:
  - -64000
  - 64000
  default: 0.0
  scaling: 1.0
  implemented: final
overrides: {}
last_updated: '2026-11-30'
doc_revision: '2026.11'
---
# FricIStatPos

Breakaway (static) friction level for the positive direction, in mA.

## Overview

`FricIStatPos` is the current needed to break the axis free and start it moving in the positive direction. It is an absolute level in mA, not an extra on top of the Coulomb level. Available on AGM800 and AGM800-EC (central-i v5).

## How it works

Methods 1 (Stribeck) and 5 (LuGre) start from this level at low speed and fade to the Coulomb level ([FricIPos](FricIPos.md)) as the speed passes [FricVStribPos](FricVStribPos.md). They use its size only. Quadrant-switching compensation ([FricQSCOn](FricQSCOn.md)) uses the difference |`FricIStatPos`| − |FricIPos| as the size of its kick. Methods 2 to 4 do not use it.

The model compares magnitudes. If the magnitude of `FricIStatPos` is smaller than that of `FricIPos`, the model uses the magnitude of `FricIPos` for breakaway.

The keyword is set separately for each direction, so an axis that is lighter one way than the other can be matched. Values saved under 5.3.0-rc4 are not converted. After upgrading from rc4, re-enter the friction settings.

## Examples

```text
AFricIStatPos=180  ; positive-direction breakaway level, mA
```

## See also

- [FricIStatNeg](FricIStatNeg.md) — the same level for the other direction
- [FricMethod](FricMethod.md)
- [Friction feedforward](00-overview.md) — tuning order
