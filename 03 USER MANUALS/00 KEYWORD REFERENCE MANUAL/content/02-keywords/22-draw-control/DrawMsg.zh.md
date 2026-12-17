---
keyword: DrawMsg
summary: 本方案的控制器邮箱，为空时为 0，否则为请求正在等待的 MessageToController 块的 ID。
can_code: 983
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
# DrawMsg

本方案的控制器邮箱：为空时为 0，否则为请求正在等待的 MessageToController 块的 ID。

## 概述

绘图控制方案的 **MessageToController** 块通过一个只容纳一个请求的邮箱，请求控制器运行一条赋值或命令，如同在终端中输入一样。`DrawMsg` 表示邮箱是否已满，以及由哪个块放入了请求。请求本身位于 [DrawMsgData](DrawMsgData.md) 中。轴前缀选择方案：`ADrawMsg` 是轴 A 上方案的邮箱。

`DrawMsg` 通过通信链路只读：方案中的块放入请求，控制器清空邮箱。写入会返回错误 `23`。

## 工作原理

- **发送。** 仅当 `DrawMsg` 读数为 0 时，块才会放入请求。块先将请求写入 `DrawMsgData`，然后将自己的块 ID 写入 `DrawMsg`。当 `DrawMsg` 不为 0 时，方案中各块发送的请求会被跳过：控制器将错误 `343` 写入[错误日志](../07-status-and-faults/ErrLog.md)，并将 [DrawMsgErrCnt](DrawMsgErrCnt.md) 加 1。没有队列。
- **运行。** 控制器的主循环每轮取出一个等待中的请求，各方案轮流进行。主循环复制该请求，将 `DrawMsg` 设为 0，使方案可以放入下一个请求，然后运行该请求。
- **清除。** 加载绘图时（上电时，或下载、擦除之后），所有方案的 `DrawMsg` 都会被设为 0。该关键字不保存至闪存。

## 示例

```text
BDrawMsg             ; 0：轴 B 的邮箱为空；否则为请求尚未运行的块的 ID
BDrawMsgData[1]      ; 方案最近一个请求的复合 CAN 码
BDrawMsgErrCnt       ; 方案中被跳过、被拒绝或执行失败的请求数
```

## 另请参阅

- [DrawMsgData](DrawMsgData.md) — 邮箱中的请求
- [DrawMsgErrCnt](DrawMsgErrCnt.md) — 方案中被跳过、被拒绝和执行失败的请求
- [绘图控制](00-overview.md) — 控制器邮箱的工作方式
