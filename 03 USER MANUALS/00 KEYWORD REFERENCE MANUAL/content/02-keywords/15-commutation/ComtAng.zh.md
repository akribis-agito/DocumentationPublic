---
keyword: ComtAng
summary: 只读的电机瞬时换相（电气）角度，以度为单位乘以 100。
availability:
- controller
- ci-master
can_code: 73
attributes:
  access: ro
  scope: axis
  flash: false
  type: scalar
  array_size: 1
  data_type: int32
  ok_in_motion: true
  ok_motor_on: true
  units: none
  range:
  - 0
  - 35999
  default: 0
  scaling: 1.0
  implemented: final
overrides: {}
last_updated: '2026-11-29'
doc_revision: '2026.11'
language: zh-CN
---
# ComtAng

只读的电机瞬时换相（电气）角度，以度为单位乘以 100。

## 概述

`ComtAng` 报告控制器用于驱动直流无刷电机相电流的瞬时换相角（电机电角度）。该值以度乘以 100 表示，在下限 0 和上限 35999 之间循环（即 0.00°–359.99°）。

换相使施加的电流矢量与磁场保持偏移，以便电机运动时高效产生力/力矩。`ComtAng` 是控制器当前使用的角度；它由通过 [ComtMode](ComtMode.zh.md) 配置的换相过程建立，并通过 [ComtStatus](ComtStatus.zh.md) 监控。角度来源取决于所配置的方法（例如，通过 [HallsAngle](HallsAngle.zh.md) / [HallsValue](HallsValue.zh.md) 的霍尔传感器，或基于编码器的反馈）。由于该关键字为只读、轴作用域且不保存至闪存，可随时查询，包括电机使能或运动中。

## 定相时如何读数

在支持 `ComtStatus[10]` 的驱动器上，方法 0 和 5 搜索期间显示施加到 A 相的磁场电角度。电压域和电流域均如此。两次施加磁场之间，读数保持上一个值。读数以 0.01° 为单位，例如 `9000` 表示 90 电气度。

搜索成功后，显示切回正常换相使用的角度，随后随电机位置变化。磁场对齐角与产生转矩所用的角度相差一个电气四分之一周，因此交接时可看到约 90° 的变化。这一显示变化本身不能用来判断轴是否转动，应同时查看编码器位置。

正常运行时，驱动器使用所选编码器或霍尔角度。方法 3 或 4 在状态 300 或 400 时已有可用的粗略角度。老化测试（[BurnInMode](../../03-special-features/burn-in/BurnInMode.zh.md)）期间显示按测试频率变化的开环角度。

## 示例

```text
AComtAng            ; query the instantaneous commutation angle (deg x100)
```

## 另请参阅

- [ComtMode](ComtMode.zh.md) — 确定角度建立方式的换相设置
- [ComtStatus](ComtStatus.zh.md) — 报告换相过程状态
- [HallsAngle](HallsAngle.zh.md) — 各霍尔状态对应的电角度
- [HallsValue](HallsValue.zh.md) — 当前霍尔传感器原始状态
- [StatReg](../07-status-and-faults/StatReg.zh.md) — 位 0 报告换相完成
