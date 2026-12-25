---
keyword: InjectTimeOn
summary: Pulse duration for pulse injection, in milliseconds.
availability:
- controller
- ci-master
can_code: 125
attributes:
  access: rw
  scope: axis
  flash: false
  type: scalar
  array_size: 1
  data_type: int32
  ok_in_motion: true
  ok_motor_on: true
  units: scaling
  range:
  - 0
  - 16384
  default: 0
  scaling: 16.384
  implemented: final
overrides:
  agd155-ec:
    range:
    - 0
    - 16000
    scaling: 16.0
  agd155-ec-var34:
    range:
    - 0
    - 16000
    scaling: 16.0
  agd155-ec-var34-3:
    range:
    - 0
    - 16000
    scaling: 16.0
  agd156-ec:
    range:
    - 0
    - 16000
    scaling: 16.0
  agd101-ec-34a:
    range:
    - 0
    - 16000
    scaling: 16.0
  agd101-ec-17a:
    range:
    - 0
    - 16000
    scaling: 16.0
  agm800-ec:
    range:
    - 0
    - 16000
    scaling: 16.0
last_updated: '2026-12-18'
doc_revision: '2026.12'
---
# InjectTimeOn

> **AGM800-EC, AGD155-EC, AGD156-EC, AGD101-EC** — This keyword remains in milliseconds. These products convert at **16 samples/ms** (62.5 µs per sample), with integer rounding where required. The 16.384 samples/ms calculations below apply to 16,384 Hz products. Product-dependent raw sample limits and defaults must be read from the controller metadata. See [Timing and units at 16,000 Hz](../01-system/03-timing/AGM800-EC-units.md).

Pulse duration for pulse injection, in milliseconds.

## Overview

`InjectTimeOn` defines the on-time (duration) of a pulse injection, in milliseconds. It applies only when [InjectType](InjectType.md) selects the pulse waveform (`InjectType = 5`), which is reserved for current-command injection (`InjectPoint = 0`). The pulse amplitude comes from [InjectCurrAmp](InjectCurrAmp.md).

## How it works

The pulse is a single, non-repeating rectangular pulse. When pulse injection starts, the output is held at the configured amplitude; the controller counts elapsed controller cycles, and once the elapsed time reaches `InjectTimeOn` the output drops to zero and remains there (the pulse does not repeat). The value is entered in milliseconds and the controller converts it internally to a whole number of controller cycles, so the realised duration is rounded to the nearest cycle. A value of 0 produces no pulse. The injected level while the pulse is high can be read back through [InjectedValue](InjectedValue.md).

## Examples

```text
AInjectTimeOn=10     ; 10 ms pulse
AInjectTimeOn       ; query the current pulse duration
```

## See also

- [InjectType](InjectType.md) — selects the pulse waveform (InjectType = 5)
- [InjectCurrAmp](InjectCurrAmp.md) — amplitude of the current pulse
- [InjectPoint](InjectPoint.md) — selects the injection location (must be 0 for the pulse)
- [InjectedValue](InjectedValue.md) — reads back the pulse level while it is high
