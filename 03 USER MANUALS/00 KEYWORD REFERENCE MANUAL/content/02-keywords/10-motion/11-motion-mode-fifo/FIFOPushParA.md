---
keyword: FIFOPushParA
summary: Pushes a parabolic (constant-acceleration) segment into the FIFO motion queue.
availability:
- controller
- ci-master
can_code: 288
attributes:
  access: rw
  scope: axis
  flash: false
  type: scalar
  array_size: 1
  data_type: int32
  ok_in_motion: true
  ok_motor_on: true
  units: func
  range:
  - -2000000000
  - 2000000000
  default: 0
  scaling: 1.0
  implemented: final
overrides: {}
last_updated: '2026-12-18'
doc_revision: '2026.12'
---
# FIFOPushParA

Pushes a parabolic (constant-acceleration) segment into the FIFO motion queue.

## Overview

`FIFOPushParA` appends a **parabolic-by-acceleration** segment (type 4 in [FIFOType](FIFOType.md)) to the queue. The value is the acceleration reference in counts/s², held constant for the duration of the segment, producing a parabolic position profile. The segment begins from the current profiler velocity. It is the acceleration-based counterpart of [FIFOPushParP](FIFOPushParP.md), which defines the segment by position delta instead.

It is one of the `FIFOPush*` functions used to fill the queue before or during motion. The entry is added at the tail. If the queue is full (no free entries), the push is rejected with error 105 and nothing is added.

See [FIFOType](FIFOType.md) for a full description of FIFO motion mode and all related keywords.

## How it works

When the controller reaches this segment, it ramps the velocity by the supplied acceleration each control sample for the segment duration, advancing the position reference accordingly. The evolving velocity and acceleration are reported in [FIFOStatus](FIFOStatus.md) (indexes 4 and 5).

The supplied magnitude must be at least one *control-sample frequency* (16 384 counts/s² at the standard 16 384 Hz control rate, 16 000 counts/s² on a 16 000 Hz product). This is the smallest acceleration the per-sample velocity step can resolve. A push below this magnitude is rejected with error 106 at push time. The accepted range is -2 000 000 000 to 2 000 000 000.

## Examples

```text
AFIFOPushParA=100000 ; queue a constant-acceleration (parabolic) segment
```

## See also

- [FIFOPushParP](FIFOPushParP.md) — parabolic segment defined by position
- [FIFOPushCycle](FIFOPushCycle.md) — set the segment duration
- [FIFOType](FIFOType.md) — full FIFO mode description
