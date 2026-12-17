---
keyword: DrawMsgData
summary: 本方案控制器邮箱中的请求：[1] 关键字的复合 CAN 码，[2] 值或参数，[3] 消息类型。
can_code: 985
availability:
- ci-master
attributes:
  access: ro
  scope: axis
  flash: false
  type: array
  array_size: 4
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
# DrawMsgData

本方案控制器邮箱中的请求：[1] 关键字的复合 CAN 码，[2] 值或参数，[3] 消息类型。

## 概述

`DrawMsgData` 保存绘图控制方案的 **MessageToController** 块留给控制器的请求。当 [DrawMsg](DrawMsg.md) 不为 0 时，请求正在等待；请求运行之后，`DrawMsgData` 会保留它，直到方案放入下一个请求。轴前缀选择方案：`ADrawMsgData` 属于轴 A 上的方案，无论其请求针对哪个轴。

`DrawMsgData` 通过通信链路只读：只有方案中的块会写入它。写入会返回错误 `23`。

## 工作原理

| 索引 | 内容 |
|---|---|
| 1 | 要运行的关键字的复合 CAN 码：其 CAN 码 + 1024 × 其轴（A = 0）+ 65536 × 其数组索引 |
| 2 | 要赋的值，或带参数命令的参数，与在终端中输入的写法相同 |
| 3 | 消息类型：赋值和带参数的命令（`AProgRun[1],1`）为 1，不带参数的命令（`AStop`）为 2 |

控制器会拒绝无法解读的请求，将错误码写入[错误日志](../07-status-and-faults/ErrLog.md)，并将 [DrawMsgErrCnt](DrawMsgErrCnt.md) 加 1：[1] 不是整数时为错误 `13`，指定了控制器没有的轴时为 `2`，[3] 既不是 1 也不是 2 时为 `3`。可以解读的请求按在终端中输入同一行的方式运行，被拒绝或执行失败时返回相同的错误。

加载绘图时（上电时，或下载、擦除之后），所有方案的所有索引都会被设为 0。`DrawMsgData` 不保存至闪存。

## 示例

轴 B 上的方案发出 `BSpeed=12345`：

```text
BDrawMsgData[1]      ; 1162：Speed (138) + 1024 × 轴 B (1)
BDrawMsgData[2]      ; 12345
BDrawMsgData[3]      ; 1：赋值
```

`AProgRun[1],1`（以线程 1 运行任务 1）为：[1] = 65734，即 [ProgRun](../17-user-program/02-program-execution/ProgRun.md) (198) + 65536 × 索引 1；[2] = 1；[3] = 1。

## 另请参阅

- [DrawMsg](DrawMsg.md) — 是否有请求在等待，以及来自哪个块
- [DrawMsgErrCnt](DrawMsgErrCnt.md) — 方案中被跳过、被拒绝和执行失败的请求
- [绘图控制](00-overview.md) — 控制器邮箱的工作方式
