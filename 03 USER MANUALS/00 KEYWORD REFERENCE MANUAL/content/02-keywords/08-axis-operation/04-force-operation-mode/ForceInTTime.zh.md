---
keyword: ForceInTTime
summary: 力控制判定到位前必须在稳定窗口内保持的最小驻留时间。
availability:
- controller
- ci-master
can_code: 733
attributes:
  access: rw
  scope: axis
  flash: true
  type: scalar
  array_size: 1
  data_type: int32
  ok_in_motion: true
  ok_motor_on: true
  units: scaling
  range:
  - 0
  - 163840
  default: 64
  scaling: 16.384
  implemented: final
overrides:
  agd155-ec:
    range:
    - 0
    - 160000
    default: 62
    scaling: 16.0
  agd155-ec-var34:
    range:
    - 0
    - 160000
    default: 62
    scaling: 16.0
  agd155-ec-var34-3:
    range:
    - 0
    - 160000
    default: 62
    scaling: 16.0
  agd156-ec:
    range:
    - 0
    - 160000
    default: 62
    scaling: 16.0
  agd101-ec-34a:
    range:
    - 0
    - 160000
    default: 62
    scaling: 16.0
  agd101-ec-17a:
    range:
    - 0
    - 160000
    default: 62
    scaling: 16.0
  agm800-ec:
    range:
    - 0
    - 160000
    default: 62
    scaling: 16.0
last_updated: '2026-10-10'
doc_revision: '2026.11'
language: zh-CN
---
# ForceInTTime

> **AGM800-EC、AGD155-EC、AGD156-EC、AGD101-EC** — 此关键字仍以毫秒为单位。这些产品按 **16 个采样/ms**（每采样 62.5 µs）换算，必要时进行整数舍入。下文的 16.384 个采样/ms 计算适用于 16,384 Hz 产品。各产品的内部采样数范围和默认值应以控制器元数据为准。 参见 [16,000 Hz 下的时间与单位](../../01-system/03-timing/AGM800-EC-units.zh.md)。

力控制判定到位前必须在稳定窗口内保持的最小驻留时间。

## 概述

`ForceInTTime` 定义了力误差（[ForceErr](ForceErr.md)）必须持续保持在稳定窗口（[ForceInTTol](ForceInTTol.md)）内的最小时间（单位：毫秒），之后轴才在 [ForceInTStat](ForceInTStat.md) 中被视为已到位。在力模式下当 [ForceCmdSrc](ForceCmdSrc.md) = 1 或 2 时适用；在电流模式（[OperationMode](../01-general-keywords/OperationMode.md) = 1）下当 [CurrCmdSrc](../03-current-operation-mode/CurrCmdSrc.md) = 1 或 2 时也适用，此时误差为 `CurrRef − MotorCurr`。

## 工作原理

内部驻留计数器仅在 [ForceInTStat](ForceInTStat.md) = 3 时激活。控制器每个周期测试 `|ForceErr| <= ForceInTTol`；若为真则递增计数器，否则将其重新清零。一旦计数器达到 `ForceInTTime`，轴即被视为已到位（`ForceInTStat` = 4），且对该指令项不再检查稳定条件。

值为 `0` 表示一旦 `ForceErr` 首次进入窗口，轴即被判定为已到位（无需驻留）。

## 示例

```text
AForceInTTime=50     ; require 50 ms within the settling window
```

### 边界情况

- **错误模式 / 错误源**——仅当 [OperationMode](../01-general-keywords/OperationMode.md) = 4 且 [ForceCmdSrc](ForceCmdSrc.md) ∈ {1, 2}，或 OperationMode = 1 且 [CurrCmdSrc](../03-current-operation-mode/CurrCmdSrc.md) ∈ {1, 2} 时使用；其他情况下忽略。
- **零值**——一旦误差进入 [ForceInTTol](ForceInTTol.md) 一个周期即锁存到位（驻留为零）。
- **超出容差**——在驻留期间离开窗口会将驻留计数器重新清零；驻留必须连续累计。
- **超出范围**——超出 `0`–`163840` 的值将被拒绝。
- **保存**——可保存至闪存。

## 另请参阅

- [ForceInTTol](ForceInTTol.md) —— 稳定窗口
- [ForceInTStat](ForceInTStat.md) —— 由该定时器驱动的到位状态
- [ForceErr](ForceErr.md) —— 与窗口比较的误差
