---
keyword: PDFactDen
summary: Denominator of the scaling factor applied to detected pulses before accumulation into PDPos.
availability:
- controller
- ci-master
can_code: 119
attributes:
  access: rw
  scope: axis
  flash: true
  type: scalar
  array_size: 1
  data_type: int32
  ok_in_motion: true
  ok_motor_on: true
  units: none
  range:
  - 1
  - 16777215
  default: 1000
  scaling: 1.0
  implemented: final
overrides: {}
last_updated: '2026-11-30'
doc_revision: '2026.11'
---
# PDFactDen

Denominator of the scaling factor applied to detected pulses before accumulation into PDPos.

## Overview

`PDFactDen` is the denominator of the scaling factor applied to the number of pulses detected, before the sign correction and accumulation into the internal counter [PDPos](PDPos.md). Together with the numerator [PDFact](PDFact.md) it forms the rational scale `PDFact / PDFactDen` that converts incoming pulse counts into `PDPos` increments, letting the decoded pulse-and-direction command be matched to the desired axis resolution. The minimum value is `1` (division by zero is not allowed).

## How it works

Each controller cycle the increment added to [PDPos](PDPos.md) is:

```text
PDPos increment = (pulses this cycle) × PDFact / PDFactDen
```

On v5 standalone drives using their local P/D input, [PDEncDir](PDEncDir.md) selects whether `PDPos` adds the scaled increment (0) or subtracts it (1). Changing this setting leaves the sign of `PDVel` unchanged.

The minimum value is `1` (the ratio is undefined at 0), and the maximum is 16,777,215. Because the per-cycle remainder of the division is carried forward, even a non-integer `PDFact/PDFactDen` ratio accumulates into `PDPos` exactly, without drift — see [PDFact](PDFact.md).

## Examples

```text
APDFactDen=4         ; 4 input pulses per PDFact numerator
APDFactDen=1000      ; default denominator (with default PDFact=1000, ratio = 1)
APDFactDen          ; read the current denominator
```

## See also

- [PDFact](PDFact.md) — numerator of the scaling factor (and the exact-remainder mechanism)
- [PDPos](PDPos.md) — counter the scaling is accumulated into
- [PDEncDir](PDEncDir.md) — position count direction for the local P/D input
