---
summary: Selects the encoder/feedback source for the gantry yaw measurement.
keyword: GantryFdbkSrc
availability:
- controller
- ci-master
can_code: 673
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
  - 0
  - 2147483647
  default: 2
  scaling: 1.0
  implemented: final
overrides: {}
last_updated: '2026-11-30'
doc_revision: '2026.11'
---
# GantryFdbkSrc

Selects the feedback source used for the common (linear) gantry position in dual-loop gantry mode.

## Overview

`GantryFdbkSrc` is a pointer that selects which feedback variable supplies the common (linear) gantry position when **dual-loop gantry control** is active ([GantryDLoopOn](../01-general-variables/GantryDLoopOn.md) = 1). The value written is the numeric code of the source variable (the same numbering used by other source-pointer keywords such as a gear master or virtual encoder); the default `0` leaves no external source selected. The referenced variable must be a 64-bit parameter; the write is validated and rejected if the code is out of range (error `77`), names an invalid axis (error `78`), uses a bad array index (error `79`), points at a function rather than a parameter (error `80`), or references a non-64-bit parameter (error `305`). It is axis-scoped, saved to flash, and can be set only with the motor off and not in motion.

In ordinary (single-loop) gantry control the position loop is driven from the two main encoders combined into a common-mode feedback (see [GantryFdbk](GantryFdbk.md)). In **dual-loop** gantry control the controller instead closes the linear position loop on the feedback that `GantryFdbkSrc` points to — typically a direct load-side measurement at the moving stage — while still using the two motor encoders for the inner velocity loop and for the yaw (differential) loop. The source selected here is conventionally referred to as the load feedback for the gantry; the two main motor encoders then become the auxiliary feedback reported by [GantryAuxFdbk](GantryAuxFdbk.md), whose derivative is [GantryAuxVel](GantryAuxVel.md). See the [dual-loop gantry control overview](../04-dual-loop-gantry-control/00-overview.md) for how each feedback and velocity term is sourced in the three modes.

## How it works

When dual-loop gantry mode is engaged, the controller resolves `GantryFdbkSrc` to the live value of the chosen variable each control cycle and uses it (offset so the linear position does not jump at the moment of engagement) as the common-mode position feedback for the master axis. The two motor encoders continue to provide the differential (yaw) feedback and the velocity-loop feedback. Because the pointer is resolved when written, change it only while the motor is off.

## Examples

```text
AGantryFdbkSrc=<code> ; point the linear loop at a chosen load-side feedback source (use the CAN code of that source)
AGantryFdbkSrc       ; read the configured source code
```

### Edge cases

- **Motor on / in motion at write** — rejected (error `22` with motor on, error `21` in motion).
- **Single-loop mode** ([GantryDLoopOn](../01-general-variables/GantryDLoopOn.md) = 0) — `GantryFdbkSrc` is **not consulted**; the linear loop closes on the motor-encoder common-mode and the source pointer sits unused.
- **Source = 0 (default)** — no load source is bound; if dual-loop is enabled the load-feedback pointer reads zero and the linear loop has no meaningful feedback. Configure a valid source before enabling gantry.
- **Invalid source code** — the write is rejected with a specific error (out-of-range code `77`, invalid axis `78`, bad array index `79`, function instead of parameter `80`, or non-64-bit reference `305`) and the previously stored source is kept.
- **Set on wrong axis** — consulted on the master axis only; writes elsewhere are stored but ignored.
- **Engagement offset** — at gantry engagement the controller computes an offset between the load source and the current [PosRef](../../10-motion/01-kinematics-status/PosRef.md) so the reported linear position does not jump.
- **Save** — flash-saveable; the pointer is re-resolved at boot.
- **Platform** — Standalone and Central-i v5 on axes configured for gantry operation.

## See also

- [GantryDLoopOn](../01-general-variables/GantryDLoopOn.md) — enables the dual-loop mode that uses this source
- [GantryAuxFdbk](GantryAuxFdbk.md) — the motor-encoder feedback in dual-loop mode (derived alongside this source)
- [GantryAuxVel](GantryAuxVel.md) — velocity derived from the auxiliary feedback
- [GantryFdbk](GantryFdbk.md) — common/differential gantry feedbacks
- [GantryOn](../01-general-variables/GantryOn.md) — enables gantry MIMO control
