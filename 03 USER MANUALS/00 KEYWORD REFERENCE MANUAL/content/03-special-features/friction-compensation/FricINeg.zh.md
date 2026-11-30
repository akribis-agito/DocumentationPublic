---
keyword: FricINeg
summary: 负方向的库仑（滑动）摩擦补偿电流，单位为 mA。
availability:
- ci-master
can_code: 929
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
language: zh-CN
---
# FricINeg

负方向的库仑（滑动）摩擦补偿电流，单位为 mA。

## 概述

`FricINeg` 是轴越过死区后，在负方向保持运动所需的摩擦电流，单位为 mA。适用于 AGM800 和 AGM800-EC（central-i v5）。

## 工作原理

方法 2、3 和 4 把 `FricINeg` 作为带符号的电平使用：通常为负值。方法 1 和 5 只使用其幅值，符号取自运动方向。象限切换补偿用它计算起动超出量（|[FricIStatNeg](FricIStatNeg.md)| − |FricINeg|）。

不要用这个电平承载重力或其他恒定偏置；请将其放入 [TorqCompFix](../../02-keywords/09-current-and-voltage/03-current-compensation/TorqCompFix.md)，`FricINeg` 只用于摩擦。

该关键字按方向分别设置，因此可以匹配两个方向负载不同的轴。在 5.3.0-rc4 下保存的值不会被转换。从 rc4 升级后，请重新输入摩擦设置。

## 示例

```text
AFricINeg=-120     ; 负方向库仑摩擦补偿电流，mA
```

## 另请参阅

- [FricIPos](FricIPos.md) — 另一方向的同一电平
- [FricMethod](FricMethod.md)
- [摩擦前馈](00-overview.md) — 整定顺序
