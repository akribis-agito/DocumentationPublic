---
keyword: DrawConsData
summary: 本方案控制台邮箱中等待的消息，[1] 消息编号，[2..6] 最多五个值。
last_updated: '2026-12-16'
doc_revision: '2026.12'
can_code: 978
availability:
- ci-master
attributes:
  access: ro
  scope: axis
  flash: false
  type: array
  array_size: 7
  data_type: float64
  ok_in_motion: true
  ok_motor_on: true
  units: none
  range: null
  default: 0.0
  scaling: 1.0
  implemented: final
overrides: {}
language: zh-CN
---
# DrawConsData

本方案控制台邮箱中等待的消息：[1] 消息编号，[2..6] 最多五个值。

## 概述

`DrawConsData` 保存绘图控制方案的 **MessageToConsole** 块留给 PCSuite 的消息。当 [DrawConsole](DrawConsole.md) 不为 0 时，该消息有效。轴前缀选择方案：`ADrawConsData` 属于轴 A 上的方案。

`DrawConsData` 通过通信链路只读：只有方案中的块会写入它。写入会返回错误 `23`。

## 工作原理

| 索引 | 内容 |
|---|---|
| 1 | 消息编号。方案对其 MessageToConsole 块的每次 Send 计数，无论消息被放入还是被跳过，因此编号出现间断表示有消息被跳过 |
| 2..6 | 消息中各表达式的值，按其占位符的顺序排列。PCSuite 按各占位符的格式显示每个值 |

值少于五个的消息不会写入未使用的索引，因此这些索引可能仍保存着之前某条消息的值。

加载绘图时（上电时，或下载、擦除之后），所有方案的所有索引都会被设为 0。`DrawConsData` 不保存至闪存。

## 示例

```text
BDrawConsole         ; 17：块 17 的消息在轴 B 的邮箱中等待
BDrawConsData[1]     ; 该消息的编号
BDrawConsData[2]     ; 其第一个占位符的值
BDrawConsole=0       ; 清空邮箱
```

## 另请参阅

- [DrawConsole](DrawConsole.md) — 是否有消息在等待，以及来自哪个块
- [绘图控制](00-overview.md) — 控制台邮箱的工作方式
