---
keyword: SettleStat
summary: 按位报告常开窗口和运动后窗口 A、B、C 的到位状态。
availability:
- controller
- ci-master
can_code: 977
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
  - 127
  default: 0
  scaling: 1.0
  implemented: final
overrides: {}
last_updated: '2026-12-09'
doc_revision: '2026.12'
language: zh-CN
---
# SettleStat

按位报告常开窗口和运动后窗口 A、B、C 的到位状态。

## 概述

`SettleStat` 同时判断多个位置窗口，每个窗口有自己的容差（[SettleTol](SettleTol.md)）和驻留时间（[SettleTime](SettleTime.md)）。它是只读参数，与 [InTargetStat](InTargetStat.md) 并存；`InTargetStat` 及其 [InTargetTol](InTargetTol.md)/[InTargetTime](InTargetTime.md) 含义不变。

| 位 | 值 | 含义 |
|----|----|----|
| 0 | 1 | 常开窗口：`\|PosErr\| ≤ SettleTol[4]` 持续至少 `SettleTime[4]`。运动中和静止时都判断。 |
| 1 | 2 | 窗口 A，锁存 |
| 2 | 4 | 窗口 A，非锁存 |
| 3 | 8 | 窗口 B，锁存 |
| 4 | 16 | 窗口 B，非锁存 |
| 5 | 32 | 窗口 C，锁存 |
| 6 | 64 | 窗口 C，非锁存 |

## 工作原理

每个控制周期在规划器之后，各窗口将 [PosErr](../01-kinematics-status/PosErr.md) 与自己的容差比较。误差在窗口内时驻留计数器递增，离开窗口时清零；计数达到该窗口的 `SettleTime` 时置位。

- **锁存**（位 1、3、5）：置位后即使误差离开窗口也保持，直到下一次运动开始才清除。
- **非锁存**（位 2、4、6）：误差一离开窗口就清除，重新满足完整驻留时间后再置位。
- 窗口 A、B、C 只在没有运动时判断（`InTargetStat` ≠ 2）。运动开始时位 1–6 清零。上电使能后、第一次运动前也会判断。
- 常开窗口（位 0）始终判断，包括运动过程中。
- 只在位置/速度控制下判断。电机关闭或处于电流/力控制（[OperationMode](../../08-axis-operation/01-general-keywords/OperationMode.md) `= 0` 或 `1`）时 `SettleStat = 0`。

各窗口的进入时间见 [SettleMeas](SettleMeas.md)。

## 示例

```text
ASettleTol[1]=300   ; 窗口 A
ASettleTol[2]=100   ; 窗口 B
ASettleTol[3]=30    ; 窗口 C
ASettleTol[4]=1000  ; 常开窗口
ASettleTime[1]=2    ; A 需保持 2 ms
AAbsTrgt=20000
ABegin
ASettleStat         ; 例如 63 = 常开 + A、B、C 锁存 + A、B 非锁存（C 已离开窗口）
```

### 边界情况

- **电机关闭：**`SettleStat = 0`。
- **电流/力控制：**`SettleStat = 0`；请使用 [InTargetStat](InTargetStat.md) 和 [InTargetVelTh](InTargetVelTh.md)。
- **往复运动：**在两次往复之间的停顿中判断窗口 A–C，下一次往复开始时清零。
- **仿真模式（`MotorType` = 5）：**`PosErr` 为零，所有窗口都满足。

## 另请参阅

- [SettleTol](SettleTol.md) — 各窗口容差
- [SettleTime](SettleTime.md) — 各窗口驻留时间
- [SettleMeas](SettleMeas.md) — 各窗口的整定时间
- [InTargetStat](InTargetStat.md) — 单窗口到位状态，含义不变
