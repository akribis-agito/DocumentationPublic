---
keyword: EventCntr
summary: 报告轴的事件脉冲计数。
availability:
- controller
- ci-master
can_code: 186
attributes:
  access: rw
  scope: axis
  flash: false
  type: scalar
  array_size: 1
  data_type: int32
  ok_in_motion: true
  ok_motor_on: true
  units: none
  range:
  - -2147483648
  - 2147483647
  default: 0
  scaling: 1.0
  implemented: final
overrides: {}
last_updated: '2026-11-29'
doc_revision: '2026.11'
language: zh-CN
---
# EventCntr

报告轴的事件脉冲计数。

## 何时读取计数

在 Central-i 增量编码器轴上，固定间隔模式（[EventType](EventType.zh.md) = 1）在收到事件指示后刷新计数。读数可能滞后于实际脉冲数。

使用 [EventLoad](EventLoad.zh.md) 的硬件缓冲表模式（EventType = 3）在准备表时将计数清零。表运行期间，即使已经输出脉冲，反复读取 `EventCntr` 仍会得到 0。远端报告表结束后，控制器读取最终计数，并与所选表项数核对。确认 [EventStatus](EventStatus.zh.md) 的 Complete 位（位 3）已置位且 Fault 位（位 4）为零，再读取最终计数。

其他模式通常在 [EventOn](EventOn.zh.md) 从 0 变为 1 时清零。可写入 0 手动清零；驱动器接管并处理硬件缓冲表期间，写入请求会被拒绝。

```text
AEventCntr
```
