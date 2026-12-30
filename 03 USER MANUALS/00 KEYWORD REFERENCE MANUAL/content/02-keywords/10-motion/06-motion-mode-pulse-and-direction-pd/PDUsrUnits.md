---
keyword: PDUsrUnits
summary: Counts-per-user-unit scale for converting PDPos and PDVel to user units on query.
availability:
- controller
- ci-master
can_code: 66
attributes:
  access: rw
  scope: axis
  flash: true
  type: scalar
  array_size: 1
  data_type: int32
  ok_in_motion: false
  ok_motor_on: false
  units: none
  range:
  - 1
  - 2147483647
  default: 65536
  scaling: 1.0
  implemented: final
overrides: {}
last_updated: '2026-12-29'
doc_revision: '2026.12'
---
# PDUsrUnits

Counts-per-user-unit scale for converting PDPos and PDVel to user units on query.

## Overview

`PDUsrUnits` scales the internal pulse-and-direction variables [PDPos](PDPos.md) and [PDVel](PDVel.md) from the controller's internal counts to user units when a host or a user program reads these statuses. It parallels the feedback-side [UsrUnits](../../03-encoder/01-general-settings/UsrUnits-AuxUsrUnits.md) but applies only to the P/D status group. It affects the reported value only, not the internal control computation. The default `65536` is a scale of one count per user unit.

## How it works

Like `UsrUnits`, `PDUsrUnits` is a ratio relative to a base of `65536`: the effective scale is `PDUsrUnits / 65536` counts per user unit. When a P/D status is read the controller divides the internal count value by this ratio:

$$
\text{Queried PDPos [user units]} = \frac{\text{Controller PDPos [counts]}}{\big(\text{PDUsrUnits} / 65536\big)} = \text{counts} \cdot \frac{65536}{\text{PDUsrUnits}}
$$

The default `65536` means a factor of 1 (values shown directly in counts). Only `PDPos` and `PDVel` belong to the P/D user-units group, so this scaling does not affect any other keyword.

A user program that reads `PDPos` or `PDVel` gets the scaled value with its fraction cut off, not rounded, and a read through a pointer returns the stored counts; see [UsrUnits](../../03-encoder/01-general-settings/UsrUnits-AuxUsrUnits.md).

To express "*N* internal counts = 1 user unit", set `PDUsrUnits = N × 65536`.

## Examples

```text
APDUsrUnits=65536    ; 1 count per user unit (default)
APDUsrUnits=327680   ; 5 counts per user unit (ratio 5 = 5 x 65536)
APDUsrUnits         ; read the current scale
```

## See also

- [PDPos](PDPos.md) — scaled P/D counter reported in these user units
- [PDVel](PDVel.md) — P/D velocity reported in these user units
- [UsrUnits](../../03-encoder/01-general-settings/UsrUnits-AuxUsrUnits.md) — the equivalent ratio for encoder-feedback position
