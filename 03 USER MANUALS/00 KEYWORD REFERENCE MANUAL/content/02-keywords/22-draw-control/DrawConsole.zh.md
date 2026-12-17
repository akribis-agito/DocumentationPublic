---
keyword: DrawConsole
summary: 本方案的控制台邮箱，为空时为 0，否则为消息正在等待的 MessageToConsole 块的 ID。
last_updated: '2026-12-16'
doc_revision: '2026.12'
can_code: 977
availability:
- ci-master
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
  - 0
  - 2147483647
  default: 0
  scaling: 1.0
  implemented: final
overrides: {}
language: zh-CN
---
# DrawConsole

本方案的控制台邮箱：为空时为 0，否则为消息正在等待的 MessageToConsole 块的 ID。

## 概述

绘图控制方案的 **MessageToConsole** 块通过一个只容纳一条消息的邮箱，向 PCSuite 的绘图控制日志发送一行。`DrawConsole` 表示邮箱是否已满，以及由哪个块放入了消息。消息本身位于 [DrawConsData](DrawConsData.md) 中。轴前缀选择方案：`ADrawConsole` 是轴 A 上方案的邮箱。

支持 MessageToConsole 的 PCSuite 版本在方案处于调谐模式、状态更新已启用且未选中“不显示方案消息”时轮询并清空邮箱。暂停轮询时，待处理的消息保留在邮箱中。

## 工作原理

- **发送。** 仅当 `DrawConsole` 读数为 0 时，块才会放入消息。块先将消息写入 `DrawConsData`，然后将自己的块 ID 写入 `DrawConsole`。当 `DrawConsole` 不为 0 时，方案中各块发送的所有消息都会被跳过，没有队列。
- **清空。** `DrawConsole` 不为 0 时，PCSuite 读取 `DrawConsData`，然后向 `DrawConsole` 写入 0。请只写入 0：任何其他值都会使方案中的块认为邮箱已满并跳过其消息。
- **清除。** 加载绘图时（上电时，或下载、擦除之后），所有方案的 `DrawConsole` 都会被设为 0。该关键字不保存至闪存。

## 示例

```text
BDrawConsole         ; 0：轴 B 的邮箱为空；17：块 17 的消息正在等待
BDrawConsData[1]     ; 该消息的编号
BDrawConsole=0       ; 读取消息后清空邮箱
```

## 另请参阅

- [DrawConsData](DrawConsData.md) — 邮箱中等待的消息
- [绘图控制](00-overview.md) — 控制台邮箱的工作方式
