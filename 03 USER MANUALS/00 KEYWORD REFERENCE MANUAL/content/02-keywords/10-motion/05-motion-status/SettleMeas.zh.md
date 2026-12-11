---
keyword: SettleMeas
summary: 上次运动的运动时间及各窗口的整定时间，单位 ms。
availability:
- controller
- ci-master
can_code: 980
attributes:
  access: ro
  scope: axis
  flash: false
  type: array
  array_size: 11
  data_type: float32
  ok_in_motion: true
  ok_motor_on: true
  units: ms
  range:
  - -1
  - 3.40282e+38
  default: -1
  scaling: 1.0
  implemented: final
overrides: {}
last_updated: '2026-12-10'
doc_revision: '2026.12'
language: zh-CN
---
# SettleMeas

上次运动的运动时间及各窗口的整定时间，单位 ms。

## 概述

`SettleMeas` 报告上次运动后轴进入窗口 A、B、C 的时间。单位为毫秒（浮点数）；`-1` 表示未测得。不影响 [MotionSamples](MotionSamples.md)，后者仍以控制周期为单位。

| 索引 | 含义 |
|----|----|
| 1 | 运动时间（规划器时间），运动结束时由 `MotionSamples[1]` 换算成 ms |
| 2 / 4 / 6 | 窗口 A / B / C：从运动开始到首次进入窗口 |
| 3 / 5 / 7 | 窗口 A / B / C：从运动结束到首次进入窗口 |
| 8 / 9 / 10 | 窗口 A / B / C：从运动结束到最近一次使非锁存位置位的进入 |

"进入"指误差进入窗口的那个周期，不含 [SettleTime](SettleTime.md)。索引 3/5/7 为 `0` 表示运动结束后第一个周期误差就已在窗口内。

## 工作原理

固件内部按整数控制周期计数，只在写入结果时换算成毫秒，换算系数与 [InTargetTime](InTargetTime.md) 相同。因此每个值都是一个控制周期的整数倍：AGM800 为 1/16.384 ms，AGM800-EC 为 1/16 ms。

索引 2–7 在 [SettleStat](SettleStat.md) 中对应窗口的锁存位置位时写入，每次运动写一次，因此：

$$
\text{SettleMeas}[2w] = \text{SettleMeas}[1] + \text{SettleMeas}[2w+1]
$$

索引 8–10 在非锁存位每次重新置位时更新；如果误差从未离开窗口，则与 3/5/7 相同。

运动开始和电机关闭时所有条目置为 `-1`。从未进入的窗口保持 `-1`。只使能不运动不会写入任何值。

## 示例

```text
ASettleMeas[3]   ; 进入窗口 A 的整定时间，ms
ASettleMeas[10]  ; 最近一次重新进入窗口 C，ms
```

### 边界情况

- **只读。**
- **电流/力控制：**不判断窗口；保留上次的值，直到下一次运动或电机关闭。
- **计数上限：**内部周期计数最大 2,000,000,000 个周期。

## 另请参阅

- [SettleStat](SettleStat.md)、[SettleTol](SettleTol.md)、[SettleTime](SettleTime.md)
- [MotionSamples](MotionSamples.md) — `InTargetStat` 的运动/整定时间，以控制周期为单位，含义不变
