---
keyword: FricIStatNeg
summary: 负方向的克服静摩擦所需的起动电流，单位为 mA。
availability:
- ci-master
can_code: 934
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
# FricIStatNeg

负方向的克服静摩擦所需的起动电流，单位为 mA。

## 概述

`FricIStatNeg` 是克服静摩擦、使轴开始向负方向运动所需的电流。该值表示起动所需的总补偿电流，单位为 mA。适用于 AGM800 和 AGM800-EC（central-i v5）。

## 工作原理

方法 1（Stribeck）和 5（LuGre）在低速时从该电平开始，速度越过 [FricVStribNeg](FricVStribNeg.md) 后衰减到库仑摩擦补偿电流（[FricINeg](FricINeg.md)）。它们只使用其幅值。象限切换补偿（[FricQSCOn](FricQSCOn.md)）以差值 |`FricIStatNeg`| − |FricINeg| 作为补偿电流的大小。方法 2 至 4 不使用该参数。

模型比较的是电流的绝对值。如果 `FricIStatNeg` 的绝对值小于 `FricINeg` 的绝对值，模型使用后者作为起动电流幅值。

该关键字按方向分别设置，因此可以匹配两个方向负载不同的轴。在 5.3.0-rc4 下保存的值不会被转换。从 rc4 升级后，请重新输入摩擦设置。

## 示例

```text
AFricIStatNeg=-180  ; 负方向起动电平，mA
```

## 另请参阅

- [FricIStatPos](FricIStatPos.md) — 另一方向的同一电平
- [FricMethod](FricMethod.md)
- [摩擦前馈](00-overview.md) — 整定顺序
