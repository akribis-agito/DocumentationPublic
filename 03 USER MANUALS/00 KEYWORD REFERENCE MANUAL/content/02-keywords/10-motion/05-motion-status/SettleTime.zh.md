---
keyword: SettleTime
summary: SettleStat 各位置位前，误差需在对应窗口内保持的驻留时间。
availability:
- controller
- ci-master
can_code: 979
attributes:
  access: rw
  scope: axis
  flash: true
  type: array
  array_size: 5
  data_type: int32
  ok_in_motion: true
  ok_motor_on: true
  units: scaling
  range:
  - 0
  - 163840
  default: 0
  scaling: 16.384
  implemented: final
overrides:
  agd155-ec:
    range:
    - 0
    - 160000
    default: 0
    scaling: 16.0
  agd155-ec-var34:
    range:
    - 0
    - 160000
    default: 0
    scaling: 16.0
  agd155-ec-var34-3:
    range:
    - 0
    - 160000
    default: 0
    scaling: 16.0
  agd156-ec:
    range:
    - 0
    - 160000
    default: 0
    scaling: 16.0
  agd101-ec-34a:
    range:
    - 0
    - 160000
    default: 0
    scaling: 16.0
  agd101-ec-17a:
    range:
    - 0
    - 160000
    default: 0
    scaling: 16.0
  agm800-ec:
    range:
    - 0
    - 160000
    default: 0
    scaling: 16.0
last_updated: '2026-12-09'
doc_revision: '2026.12'
language: zh-CN
---
# SettleTime

SettleStat 各位置位前，误差需在对应窗口内保持的驻留时间。

## 概述

`SettleTime[n]` 是 `|PosErr|` 需要在 [SettleTol](SettleTol.md)`[n]` 内保持的时间，满足后对应的 [SettleStat](SettleStat.md) 位才置位。索引与 `SettleTol` 一致：1–3 为窗口 A–C，4 为常开窗口。不影响 [InTargetTime](InTargetTime.md)。

## 工作原理

以毫秒输入和读出，内部按控制周期保存。误差每次离开窗口，驻留计数重新开始。每个索引默认 `0`：误差进入窗口的第一个周期即置位。保存到 Flash，可在运动中修改。

## 示例

```text
ASettleTime[1]=2     ; 窗口 A 需保持 2 ms
ASettleTime[4]=0     ; 常开位无驻留，直接跟随误差
```

### 边界情况

- **索引 0：**不使用，索引从 1 开始。
- **范围：**0 到 10 s。

## 另请参阅

- [SettleStat](SettleStat.md)、[SettleTol](SettleTol.md)、[SettleMeas](SettleMeas.md)
- [InTargetTime](InTargetTime.md) — `InTargetStat` 的驻留时间，含义不变
