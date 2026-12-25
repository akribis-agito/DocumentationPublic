---
keyword: FricVStribPos
summary: 正方向的 Stribeck 速度，单位为 counts/s（方法 1 和 5）。
availability:
- ci-master
can_code: 921
attributes:
  access: rw
  scope: axis
  flash: true
  type: scalar
  array_size: 1
  data_type: int64
  ok_in_motion: true
  ok_motor_on: true
  units: user
  range:
  - 0
  - 20000000000
  default: 0
  scaling: 1.0
  implemented: final
overrides: {}
last_updated: '2026-12-13'
doc_revision: '2026.12'
language: zh-CN
---
# FricVStribPos

正方向的 Stribeck 速度，单位为 counts/s（方法 1 和 5）。

## 概述

`FricVStribPos` 是在正方向上，起动电平衰减到库仑摩擦补偿电流所跨越的速度。单位为 counts/s，以正数输入。适用于 AGM800 和 AGM800-EC（central-i v5）。它是 5.3.0 新增的关键字（CAN 代码 921）。

## 工作原理

方法 1（Stribeck）和 5（LuGre）使用曲线

$$
F_c + (F_s - F_c)\,e^{-(v/V_s)^2}
$$

其中 $V_s$ 为 `FricVStribPos`，$F_s$ 为 [FricIStatPos](FricIStatPos.md)，$F_c$ 为 [FricIPos](FricIPos.md)。在 $v = V_s$ 时，起动超出量约剩 37%；到 $2V_s$ 时低于 2%。取值小则起动峰短而陡；取值大则额外电流持续更久。取值为 0 则去掉起动峰（轴一开始运动，输出即为库仑摩擦补偿电流）。

死区（[FricVBandPos](FricVBandPos.md)）与 Stribeck 速度是两个独立的设置：死区负责过零，Stribeck 速度负责起动。方法 2 至 4 不使用 `FricVStribPos`。

## 示例

```text
AFricVStribPos=3000     ; 起动峰在约 3000 counts/s 范围内衰减
```

## 另请参阅

- [FricVStribNeg](FricVStribNeg.md) — 另一方向的 Stribeck 速度
- [FricMethod](FricMethod.md) — 方法 1 公式
- [摩擦前馈](00-overview.md)
