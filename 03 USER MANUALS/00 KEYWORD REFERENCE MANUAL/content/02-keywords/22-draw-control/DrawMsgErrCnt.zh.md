---
keyword: DrawMsgErrCnt
summary: 自加载绘图以来，本方案中被跳过、被拒绝或执行失败的 MessageToController 请求数。
can_code: 984
availability:
- ci-master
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
  - 2147483647
  default: 0
  scaling: 1.0
  implemented: final
overrides: {}
language: zh-CN
---
# DrawMsgErrCnt

自加载绘图以来，本方案中被跳过、被拒绝或执行失败的 MessageToController 请求数。

## 概述

绘图控制方案的 **MessageToController** 请求不会向任何客户端发送回复，因此未能运行的请求只体现在[错误日志](../07-status-and-faults/ErrLog.md)和 `DrawMsgErrCnt` 中。轴前缀选择方案：`ADrawMsgErrCnt` 统计轴 A 上方案的请求。

`DrawMsgErrCnt` 通过通信链路只读。写入会返回错误 `23`。

## 工作原理

方案中的请求每出现以下一种情况，`DrawMsgErrCnt` 加 1，错误日志中增加一条带错误码的条目：

| 请求 | 错误日志中的错误码 |
|---|---|
| 因 [DrawMsg](DrawMsg.md) 仍保存着上一个请求而被跳过 | `343` |
| 因控制器无法解读而被拒绝（参见 [DrawMsgData](DrawMsgData.md)） | `13`、`2` 或 `3` |
| 运行时被拒绝或执行失败 | 在终端中输入同一行时返回的错误 |

计数达到 2147483647 后不再增加。加载绘图时（上电时，或下载、擦除之后），所有方案的计数都会被设为 0。该关键字不保存至闪存。

## 示例

```text
BDrawMsgErrCnt       ; 0：轴 B 上方案的每个请求都已无错误地运行
BDrawMsgData[1]      ; 方案最近一个请求的复合 CAN 码
```

## 另请参阅

- [DrawMsg](DrawMsg.md) — 是否有请求在等待，以及来自哪个块
- [DrawMsgData](DrawMsgData.md) — 邮箱中的请求
- [ErrLog](../07-status-and-faults/ErrLog.md) — 错误日志
- [绘图控制](00-overview.md) — 控制器邮箱的工作方式
