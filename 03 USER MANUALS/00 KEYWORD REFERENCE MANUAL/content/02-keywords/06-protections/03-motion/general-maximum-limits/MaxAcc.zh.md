---
keyword: MaxAcc
summary: 允许的最大加速度/减速度，在运动开始前进行检查。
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
language: zh-CN
---
# MaxAcc

允许的最大加速度/减速度，在运动开始前进行检查。

## 概述

在独立式和 Central-i v5 控制器上，`MaxAcc` 限制启动点动和点到点运动时允许的指令加速度与减速度。

## 工作原理

启动点动、点到点、重复点到点或产品支持的正弦点到点运动时，`Begin` 会比较 `Accel`、`Decel` 与 `MaxAcc`。任一值超过限值时，驱动器返回错误 324，运动不会启动。等于限值可以通过此项检查。

此检查仅在启动上述运动时执行。电子齿轮、脉冲方向、电子凸轮、操纵杆和 CNC 运动不使用此项启动检查。

## 版本间变化

v4 未实施此项启动检查。

## 示例

```text
AMaxAcc=2000000    ; 设置加速度和减速度上限
AMaxAcc            ; read back
```

## 另请参阅

- [MaxVel](MaxVel.md) — 速度限值（饱和 + 超速跳闸）
