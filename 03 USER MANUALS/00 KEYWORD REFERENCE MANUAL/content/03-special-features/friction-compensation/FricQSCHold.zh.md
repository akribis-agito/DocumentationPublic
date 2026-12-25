---
keyword: FricQSCHold
summary: 象限切换补偿电流前的保持时间，单位为 µs。
availability:
- ci-master
can_code: 940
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
  - 250000
  default: 0
  scaling: 1.0
  implemented: final
overrides: {}
last_updated: '2026-12-13'
doc_revision: '2026.12'
language: zh-CN
---
# FricQSCHold

象限切换补偿电流前的保持时间，单位为 µs。

## 概述

`FricQSCHold` 在速度离开死区后延迟施加象限切换补偿电流，单位为微秒。适用于 AGM800 和 AGM800-EC（central-i v5）。取值范围为 0 至 250 000 µs，默认值为 0（不延迟）。

## 工作原理

过零后紧接着的速度是整个运动中最不可靠的部分；短暂的保持时间可避免朝一个即将再次改变的方向施加补偿电流。该值按整数个控制周期取整。

`FricQSCHold` 以微秒为单位，因此在所有产品上表示相同的时间。仅在 [FricQSCOn](FricQSCOn.md) = 1 时有效。

## 示例

```text
AFricQSCHold=500   ; 离开死区后等待 0.5 ms 再施加补偿电流
```

## 另请参阅

- [FricQSCOn](FricQSCOn.md)
- [FricQSCTime](FricQSCTime.md)
