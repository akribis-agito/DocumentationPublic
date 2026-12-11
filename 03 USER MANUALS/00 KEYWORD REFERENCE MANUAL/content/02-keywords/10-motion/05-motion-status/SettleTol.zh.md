---
keyword: SettleTol
summary: 到位窗口 A、B、C 和常开窗口的位置容差。
availability:
- controller
- ci-master
can_code: 978
attributes:
  access: rw
  scope: axis
  flash: true
  type: array
  array_size: 5
  data_type: int32
  ok_in_motion: true
  ok_motor_on: true
  units: user
  range:
  - 0
  - 2147483647
  default: 10
  scaling: 1.0
  implemented: final
overrides: {}
last_updated: '2026-12-09'
doc_revision: '2026.12'
language: zh-CN
---
# SettleTol

到位窗口 A、B、C 和常开窗口的位置容差。

## 概述

`SettleTol` 设置 [SettleStat](SettleStat.md) 中各窗口对 `|PosErr|` 的容差，不影响 [InTargetTol](InTargetTol.md) 和 [InTargetStat](InTargetStat.md)。

| 索引 | 窗口 |
|----|----|
| 1 | A（运动后） |
| 2 | B（运动后） |
| 3 | C（运动后） |
| 4 | 常开 |

## 工作原理

当 $|\text{PosErr}| \le \text{SettleTol}[n]$ 时认为在窗口内。单位为用户单位，与 [PosErr](../01-kinematics-status/PosErr.md) 相同。每个索引默认 `10`，保存到 Flash，可在运动中修改。不含该关键字的旧参数文件加载后取默认值。

窗口 A、B、C 相互独立，不要求嵌套；但宽窗口通常先进入，所以当 `SettleTol[1] > SettleTol[2] > SettleTol[3]` 时，[SettleMeas](SettleMeas.md) 中的整定时间满足 A ≤ B ≤ C。

## 示例

```text
ASettleTol[1]=300
ASettleTol[2]=100
ASettleTol[3]=30
ASettleTol[4]=1000
```

### 边界情况

- **`SettleTol[n] = 0`：**需要 `PosErr` 恰好为零。
- **索引 0：**不使用，索引从 1 开始。

## 另请参阅

- [SettleStat](SettleStat.md)、[SettleTime](SettleTime.md)、[SettleMeas](SettleMeas.md)
- [InTargetTol](InTargetTol.md) — `InTargetStat` 使用的单一窗口，含义不变
