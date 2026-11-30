---
keyword: MaxAcc
summary: Maximum allowable acceleration/deceleration, checked before a motion starts.
availability:
- controller
- ci-master
can_code: 81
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
  - 100.0
  - 686700000000.0
  default: 10000000
  scaling: 1.0
  implemented: final
overrides: {}
last_updated: '2026-11-30'
doc_revision: '2026.11'
---
# MaxAcc

Maximum allowable acceleration/deceleration, checked before a motion starts.

## Overview

On standalone and Central-i v5, `MaxAcc` limits the commanded acceleration and deceleration allowed when starting jog and point-to-point moves.

## How it works

When starting a jog, PTP, repetitive PTP, or a supported sine PTP move, `Begin` compares both `Accel` and `Decel` with `MaxAcc`. If either exceeds the limit, the drive returns error 324 and the move stays stopped. A value equal to the limit passes this check.

The check runs at the start of these moves. Gear, pulse-and-direction, eCam, joystick and CNC moves use other command paths.

## Changes between versions

v4 did not enforce this start check.

## Examples

```text
AMaxAcc=2000000    ; set the acceleration and deceleration limit
AMaxAcc            ; read back
```

## See also

- [MaxVel](MaxVel.md) — velocity limit (saturation + overspeed trip)
