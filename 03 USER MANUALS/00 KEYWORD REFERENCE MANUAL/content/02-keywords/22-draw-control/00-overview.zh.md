# 绘图控制

**概述：**

绘图控制运行您在 PCSuite 中绘制的框图，即方案。PCSuite 将每个方案编译为 C 代码并下载到控制器，控制器在各自的轴上运行每个方案。绘图控制关键字的轴前缀选择该轴的方案：`ADrawConsole` 属于轴 A 上的方案。

绘图控制仅存在于 **AGM800** 和 **AGM800-EC**（Central-i 主控制器，v5）上。

## 控制台邮箱

使用支持 **MessageToConsole** 的 PCSuite 版本时，处于调谐模式的方案可通过该块在绘图控制日志中打印一行。每个方案有一个用于这些消息的邮箱，由两个关键字组成：

| 关键字 | 作用 |
|---|---|
| [DrawConsole](DrawConsole.md) | 邮箱为空时为 0，否则为消息正在等待的块的 ID |
| [DrawConsData](DrawConsData.md) | 等待中的消息：[1] 消息编号，[2..6] 最多五个值 |

1. **发送。** 当块的 Send 输入升至 0 以上时，块将方案的消息编号加一。如果 `DrawConsole` 读数为 0，块将消息写入 `DrawConsData`，然后将自己的块 ID 写入 `DrawConsole`。如果 `DrawConsole` 不为 0，则跳过该消息：邮箱只容纳一条消息，没有队列。
2. **读取。** PCSuite 读取每个处于调谐模式的方案的 `DrawConsole`。当其不为 0 时，PCSuite 读取 `DrawConsData`，以该块的颜色打印这一行，然后向 `DrawConsole` 写入 0，以便方案放入下一条消息。选中“不显示方案消息”或禁用状态更新时，PCSuite 暂停轮询，待处理的消息保留在邮箱中。
3. **清空。** 加载绘图时（上电时，或下载、擦除之后），所有方案的邮箱都会被清空，消息编号归 0。这两个关键字都不保存至闪存。

日志中消息编号出现间断，表示在邮箱已满期间有消息被跳过。

## 控制器邮箱

使用支持 **MessageToController** 的 PCSuite 版本时，当块的 Send 输入升至 0 以上时，该块请求控制器运行一条赋值或命令，如同在终端中输入一样：`ASpeed=5000`、`AStop` 或 `AProgRun[1],1`。每个方案有一个用于这些请求的邮箱，由三个关键字组成：

| 关键字 | 作用 |
|---|---|
| [DrawMsg](DrawMsg.md) | 邮箱为空时为 0，否则为请求正在等待的块的 ID |
| [DrawMsgData](DrawMsgData.md) | 请求：[1] 关键字的复合 CAN 码，[2] 值或参数，[3] 消息类型 |
| [DrawMsgErrCnt](DrawMsgErrCnt.md) | 方案中被跳过、被拒绝或执行失败的请求数 |

1. **发送。** 如果 `DrawMsg` 读数为 0，块将请求写入 `DrawMsgData`，然后将自己的块 ID 写入 `DrawMsg`。如果 `DrawMsg` 不为 0，则跳过该请求：控制器将错误 `343` 写入[错误日志](../07-status-and-faults/ErrLog.md)，并将 `DrawMsgErrCnt` 加 1。邮箱只容纳一个请求，没有队列。
2. **运行。** 控制器的主循环每轮取出一个等待中的请求，各方案轮流进行；主循环将 `DrawMsg` 设为 0，并像运行用户程序中的一行那样运行该请求。被拒绝或执行失败的请求会将其错误码写入错误日志，并将 `DrawMsgErrCnt` 加 1。不会向任何客户端发送回复。
3. **清空。** 加载绘图时（上电时，或下载、擦除之后），所有方案的邮箱都会被清空，`DrawMsgErrCnt` 归 0。这三个关键字都不保存至闪存，并且通过通信链路都是只读的。

## 产品可用性

在早于控制台邮箱的 AGM800 或 AGM800-EC 固件上，以及在其他所有产品上，`DrawConsole` 和 `DrawConsData` **不存在**：按名称读取或写入它们会返回未知关键字错误。仅当所连接的控制器具有 `DrawConsole` 时，PCSuite 才提供 MessageToConsole 块。

同样，在早于控制器邮箱的固件上以及在其他所有产品上，`DrawMsg`、`DrawMsgData` 和 `DrawMsgErrCnt` **不存在**。仅当所连接的控制器具有 `DrawMsg` 时，PCSuite 才提供 MessageToController 块。
