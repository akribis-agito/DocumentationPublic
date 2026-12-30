---
keyword: UserTimeUnit
summary: Time unit in which host software shows velocity, acceleration and jerk for an axis.
can_code: 968
availability:
- controller
- ci-master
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
  - 0
  - 2
  default: 0
  scaling: 1.0
  implemented: final
overrides: {}
last_updated: '2026-12-29'
doc_revision: '2026.12'
---
# UserTimeUnit

On firmware whose About data lists `UserTimeUnit`, each axis can store the time unit in which host software shows and accepts velocity, acceleration and jerk.

| Value | Time unit | Velocity | Acceleration | Jerk |
|---|---|---|---|---|
| 0 | Seconds (default) | unit/s | unit/s² | unit/s³ |
| 1 | Milliseconds | unit/ms | unit/ms² | unit/ms³ |
| 2 | Samples | unit/sample | unit/sample² | unit/sample³ |

The controller only stores the choice. Every value sent to or read from the controller stays in counts and seconds, and motion does not change. The host software converts, so the choice has an effect only in software that supports it, and only while [UserUnitsEn](UserUnitsEn.md) is 1 on that axis.

A sample is one control cycle: 1/16,000 s on AGM800-EC, AGD155-EC, AGD156-EC and AGD101-EC, and 1/16,384 s on most other products. The same number of units per sample is therefore a different speed on products with different control rates.

The setting is per axis and is kept by `ASave`. Parameters saved before the keyword existed load with seconds.

## Examples

```text
AUserTimeUnit=2     ; host software shows axis A in units per sample
AUserTimeUnit=0     ; back to seconds (default)
AUserTimeUnit       ; read the current setting
```

## See also

- [UserUnitsEn](UserUnitsEn.md) — master enable
- [PosUnitFct](PosUnitFct.md) — position scale factor
