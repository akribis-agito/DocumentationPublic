---
keyword: EventType
summary: 选择事件生成的比较方案（单次、按间距或按表）。
availability:
- controller
- ci-master
can_code: 180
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
  - 0
  - 4
  default: 0
  scaling: 1.0
  implemented: final
overrides: {}
last_updated: '2026-11-29'
doc_revision: '2026.11'
language: zh-CN
---
# EventType

选择事件生成的比较方案（单次、按间距或按表）。

## 概述

事件是当实际反馈位置等于所需比较位置时在指定输出上产生的脉冲。`EventType` 决定比较位置的来源，通过 [EventOn](EventOn.md) 使能。脉冲形状由 [EventPulseWid](EventPulseWid.md) 设定。

## 工作原理

| 值 | 比较方案 |
|-------|----------------|
| 0 | **单次事件** — 当反馈位置到达 [EventBegPos](EventBegPos.md) 时产生一个脉冲，随后停止生成并将 [EventOn](EventOn.md) 返回至 `0`。 |
| 1 | **按间距生成事件** — 在 [EventBegPos](EventBegPos.md) 处产生第一个脉冲；此后每经过 [EventGap](EventGap.md) 设定的距离产生一个脉冲。位置超过 [EventEndPos](EventEndPos.md) 后脉冲停止（除非 [EventAlwaysOn](EventAlwaysOn.md) 强制持续运行）。 |
| 2 | **按表生成事件** — 使用一组比较位置表，范围由 [EventTableBeg](EventTableBeg.md)（起始索引）和 [EventTableEnd](EventTableEnd.md)（结束索引）限定。控制器依次加载每个位置，并为每次事件从 [EventTableSel](EventTableSel.md) 重新加载 [EventSelect](EventSelect.md)，使每个位置可在选定的输出线上触发。比较位置来自 [EventTable](EventTable.md)，或在选定时来自已校正表 [EventTableCor](EventTableCor.md)。 |
| 3 | **按表事件（硬件缓冲）** — 与模式 2 相同的表驱动方案，但将完整的比较位置列表预加载到比较硬件的 FIFO 中，由硬件自主推进。在提供 EventTblMode 的固件中，先用 EventLoad 准备事件表，再由 EventOn 使能；旧实现可能在使能时传输事件表。由于硬件无需逐事件处理即可推进缓冲的位置，此模式支持比模式 2 更高的事件速率。仅在支持相应比较硬件的产品上可用。 |
| 4 | **立即触发** — 设置 [EventOn](EventOn.md) 时立即触发单个脉冲，无需等待位置穿越。用于按需断言事件输出（例如测试下游接线）。 |

按间距方案在窗口范围内产生规律的脉冲序列：

![按间距事件脉冲序列（起始位置至结束位置之间）](eventtype-pulse-train.svg)

### 硬件行为

比较匹配采用边沿检测：每次反馈位置穿越比较位置时仅产生一次输出动作，因此轴必须离开比较位置并重新到达，该位置才能再次触发。当 [EventPulseWid](EventPulseWid.md) 选择切换模式时，输出在每次事件时翻转状态并保持直至下一次事件（不按脉冲重新使能）；当生成被撤销使能时（即到达结束位置或计数，或单元复位后），输出返回空闲电平。

### AGM800 与 AGM800-EC 原有引擎硬件表

在提供 [EventLoad](EventLoad.md) 的固件中，模式 3 在使能前完整加载所选范围，最多 2048 行。[EventTblMode](EventTblMode.md) 可选择所有行使用首个所选行的脉冲与输出设置，或使用解析后的逐行设置。每次运行都必须重新加载。FPGA 自主推进，不为每个事件离线读取计数或下一位置。表运行期间读取 [EventCntr](EventCntr.zh.md) 仍返回 0。Complete 置位后可读取最终计数。

模式 3 将通常用于 1/T 的状态位用于事件表的故障与运行结束状态，公开的 `Vel[4]` 为零。此模式不能使用 1/T；切换到其他模式后，须取得新的计时数据才能恢复。锁存捕获仍可按其正常配置使用。

在 FPGA 5.5.0 及更高版本中，若某脉冲会与前一脉冲重叠，事件表将报故障（FPGA 5.5.0 候选版本请参阅 [EventLoad](EventLoad.md) 中的兼容性说明）。运行期间硬件报告的表故障会停止本次运行，并置位 [EventStatus](EventStatus.md) 的 Fault 位。目标 1 MHz 时事件间隔为 1 µs，500 kHz 时为 2 µs。这些是要求的测试速率，并非所有板卡或脉冲设置的合格声明。故障后应停止并重新加载。


## 示例

```text
AEventType=0         ; 在 EventBegPos 处产生单次事件
AEventType=1         ; 按间距生成事件
AEventType=2         ; 按表生成事件
AEventType=3         ; 按表生成事件，硬件缓冲
AEventType=4         ; EventOn 置位时立即触发一次事件
AEventType          ; 查询当前比较方案
```

## 另请参阅

- [EventOn](EventOn.md) — 为选定类型使能事件生成
- [EventBegPos](EventBegPos.md) — 第一个事件位置（模式 0 和 1）
- [EventGap](EventGap.md) — 事件间距（模式 1）
- [EventEndPos](EventEndPos.md) — 最后一个事件位置（模式 1）
- [EventAlwaysOn](EventAlwaysOn.md) — 按间距持续（无限）生成（模式 1）
- [EventTable](EventTable.md) / [EventTableCor](EventTableCor.md) — 位置表（模式 2 和 3）
- [EventTableSel](EventTableSel.md) — 按条目输出线选择（模式 2 和 3）
