---
keyword: EncAbsErrTime
summary: 绝对式编码器错误/告警/CRC 状况在轴故障之前允许持续的控制周期数；-1 禁用监控。
availability:
- controller
- ci-master
can_code: 423
attributes:
  access: rw
  scope: axis
  flash: true
  type: scalar
  array_size: 1
  data_type: int32
  ok_in_motion: true
  ok_motor_on: true
  units: none
  range:
  - -1
  - 10000
  default: -1
  scaling: 1.0
  implemented: final
overrides: {}
last_updated: '2026-12-13'
doc_revision: '2026.12'
language: zh-CN
---
# EncAbsErrTime

> **AGM800-EC、AGD155-EC、AGD156-EC、AGD101-EC** — 该值按 62.5 µs 的控制周期计数，因此允许的时间为 `EncAbsErrTime / 16000` 秒。相同的值比 16,384 Hz 产品长 2.4%。参见 [16,000 Hz 下的时间与单位](../../01-system/03-timing/AGM800-EC-units.zh.md)。

绝对式编码器错误/告警/CRC 状况在轴故障之前允许持续的控制周期数；-1 禁用监控。

## 概述

`EncAbsErrTime` 设置现有绝对式编码器错误处理策略对错误、告警或 CRC 状况的容忍时长。计数尚未超过阈值时，启用的错误处理使用位置外推；计数超过阈值且电机处于使能状态时，轴被关断，并在 [ConFlt](../../07-status-and-faults/ConFlt.md) 中记录对应代码。[EncStatReg](../01-general-settings/EncStatReg.md) 提供诊断信息，其当前值不一定是此处理策略所使用的依据。

它是按轴的参数，保存至闪存。该值是控制周期的计数（控制环以控制器固定的采样率运行，因此所容忍的时间为 `EncAbsErrTime` × 控制周期的周期时间）。有效范围为 `-1` 到 `10000`，默认值为 `-1`。它适用于使用串行绝对式编码器的轴（参见 [EncType](../01-general-settings/EncType-AuxEncType.md)）。

## 工作原理

每次执行现有绝对式编码器处理程序时，控制器处理该协议的错误策略输入：

| EncAbsErrTime | 行为 |
|---|---|
| -1 | 错误 / 告警 / CRC 监控被**禁用**：这些状况不计数，也不会使轴故障。 |
| 0 至 10000 | 持续的错误 / 告警 / CRC 状况会被计数；在计数期间，位置被外推以使运动继续，一旦计数超过此值，轴即故障。 |

两个可恢复的分组分别计数：

- **CRC 错误。** 到期时，[ConFlt](../../07-status-and-faults/ConFlt.md) 报告故障 `1069`。
- **错误 / 告警。** 到期时，[ConFlt](../../07-status-and-faults/ConFlt.md) 报告故障 `1068`。

对于 Central-i 主反馈，启用的错误处理优先处理 CRC，再处理错误/告警。各分支递增各自的计数器；一次处理调用中两类受监控状况均不存在时，两个计数器都复位。计数器并非按新的编码器回复数计数。

现有的**主编码器保护**路径独立于 `EncAbsErrTime`，可产生 [ConFlt](../../07-status-and-faults/ConFlt.md) 故障 `1070`。在 Central-i 上，其物理含义取决于协议和 FPGA 镜像；位 0 不能统一解释为电缆断开。

## Central-i 已接受的位置与策略质量

在 AGM800 和 AGM800-EC 固件 5.3.0 及后续版本中，活动的标准 AMP 主 BiSS-C、EnDat 和 Tamagawa 反馈使用通过 Central-i CRC1 检查、与主位置一起被接受的现有错误/告警/CRC 输入。通过 CRC1 的传输帧本身仍可能报告编码器错误。传输解码被拒绝或跳过时，已接受的位置及其策略质量均保持不变。

[EncStatReg](../01-general-settings/EncStatReg.md) 继续报告当前解码输入。因此，被拒绝的异常帧可以显示在诊断中，却不会为保留的正常样本启动编码器错误计数；被拒绝的正常帧可以清除诊断显示，却不会清除保留的异常样本所提供的策略依据。现有计数器仍按控制处理程序的执行次数计数，包括重复使用保留的异常质量，而不是按新回复数计数。`-1` 旁路、阈值及故障动作不变。

此归属规则不适用于本地控制器、辅助反馈、ADP05/AGFB、仿真或解析反馈源。复位后首个帧被接受之前，兼容性零值不代表反馈正常或已通过资格确认。共享稳定等待计数及使能策略不变。此参数及清零的诊断寄存器均不能证明物理采样年龄或完整的 Tamagawa SF/ALMC 告警状态。

## AGM800/EC 主 Tamagawa 启动

在固件 5.3.0 及后续版本中，活动的标准 AMP 主 Tamagawa 在 `EncAbsErrTime >= 0` 时，会在原有稳定等待期间及等待新有效回复期间保持先前位置。只有本控制周期新通过 CRC1 检查、且现有质量位全部清零的回复，才能建立“绝对位置加 [EncAbsOff](../01-general-settings/EncAbsOff-AuxEncAbsOff.md)”的基准；建立该基准时运动增量为零。较早周期保留的正常回复不能用于建立此基准。重写主编码器类型或子类型会重新要求满足条件，即使此前已开始跟踪。

稳定等待期间仍报告现有诊断。即使位置基准尚未建立，故障计数及动作仍按原有稳定等待结束后的时序执行；辅助编码器初始化不变。异常或不可用质量持续存在时，电机关闭状态下的位置可能一直等待，因为超时故障动作要求电机开启。这不是新增的使能联锁。

`-1` 保留原有启动路径。在等待位置基准期间切换为 `-1`，下一次处理程序执行时立即恢复普通位置计数，不额外插入零增量初始化。此旁路不能验证编码器。启动条件仅使用现有传输及质量依据，不能证明物理样本年龄、远端配置已确认或完整的 Tamagawa SF/ALMC 状态。其他反馈协议和数据源保留原有启动行为。

> [!caution]
> 设置 `-1` 会同时抑制错误、告警和 CRC 状况：在监控被禁用期间，它们都不会计入故障。**断开连接**状况独立于 `EncAbsErrTime`，且始终会被响应——`-1` 不会抑制断开连接故障。

> **可用性说明：** 在 Central-i v5 上，此关键字标记为部分实现。

## 示例

```text
AEncAbsErrTime=-1        ; disable error/warning/CRC monitoring (default)
AEncAbsErrTime=100       ; tolerate up to 100 control cycles of error/warning/CRC before faulting
AEncAbsErrTime           ; read the configured tolerance
```

## 另请参阅

- [EncStatReg](../01-general-settings/EncStatReg.md) — 当前编码器诊断及其与已接受策略质量的区别
- [ConFlt](../../07-status-and-faults/ConFlt.md) — 故障寄存器；报告代码 1068 / 1069 / 1070
- [EncType](../01-general-settings/EncType-AuxEncType.md) — 反馈类型；此适用于串行绝对式编码器
