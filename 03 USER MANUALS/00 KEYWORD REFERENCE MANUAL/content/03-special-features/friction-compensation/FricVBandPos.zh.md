---
keyword: FricVBandPos
summary: 正侧的过零死区，单位为 counts/s。
availability:
- ci-master
can_code: 930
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
# FricVBandPos

正侧的过零死区，单位为 counts/s。

## 概述

`FricVBandPos` 设定速度需要进入正侧多远，摩擦环节才给出完整电平。单位为 counts/s，以正数输入。适用于 AGM800 和 AGM800-EC（central-i v5）。

## 工作原理

零速附近运动方向不确定，该死区规定环节如何处理：

| 方法 | `FricVBandPos` 的用途 |
|---|---|
| 1（Stribeck） | 过零平滑（tanh）建立的宽度 |
| 2（线性） | 从 0 到库仑摩擦补偿电流的斜坡宽度 |
| 3（滞环） | 电平切换到正侧的速度 |
| 4（间隙） | 通往正侧电平的斜坡宽度 |
| 象限切换 | 死区：速度离开该带之前不施加补偿电流 |

LuGre（方法 5）不使用死区，而使用 [FricVStribPos](FricVStribPos.md)。死区为 0 表示"在零速处切换"。

## 示例

```text
AFricVBandPos=200      ; 速度超过 200 counts/s 后给出完整电平
```

## 另请参阅

- [FricVBandNeg](FricVBandNeg.md) — 另一侧的死区
- [FricVStribPos](FricVStribPos.md) — Stribeck 速度（不同的参数）
- [摩擦前馈](00-overview.md)
