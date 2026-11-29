---
keyword: CIOfflineSend
summary: 执行所选轴的离线寄存器事务。
availability:
- controller
- ci-master
can_code: 502
attributes:
  access: ro
  scope: axis
  flash: false
  type: scalar
  array_size: 1
  data_type: int32
  ok_in_motion: true
  ok_motor_on: true
  units: func
  range:
  - 0
  - 0
  default: 0
  scaling: 1.0
  implemented: final
overrides: {}
last_updated: '2026-06-02'
doc_revision: '2026.06'
language: zh-CN
---
# CIOfflineSend

执行所选轴的离线寄存器事务。

## AGM800 / AGM800-EC

在 AGM800 和 AGM800-EC 上，先将请求写入所选轴的 [CIOfflineData](CIOfflineData.zh.md)，再执行 `CIOfflineSend`。命令通过邮箱 2 访问远端寄存器，等待本次请求完成后返回。

先检查命令应答和 `CIOfflineData[5]`。只有读取成功时，`CIOfflineData[4]` 才会更新。读取失败时，该字段保留上一次成功读取的值。

端口未连接时，命令返回错误 159。队列已满或已停止时，命令返回错误 151。超时、CRC 错误或应答格式错误后，如果硬件端口已连接且发送空闲，新的请求会先尝试清理上一次事务，再发送本次请求。恢复超时时，命令返回错误 151，之后的请求可以再次尝试恢复。失败的写入须由调用方决定是否重试。已进入队列的事务结束时记入 [OfflineBLog](OfflineBLog.zh.md)。

## 示例

先将远端寄存器地址写入 `ACIOfflineData[2]`，再在同一轴上执行读取。

```text
ACIOfflineData[1]=0
ACIOfflineSend
ACIOfflineData[5]   ; 检查命令应答和事务结果
ACIOfflineData[4]   ; 仅读取成功时使用
```

## 独立控制器

独立控制器直接访问本地 FPGA 寄存器。[1] 的取值 0、1、2、3 分别表示 32 位读、32 位写、16 位读和 16 位写。16 位读按有符号数返回。如需无符号值，取结果的低 16 位。检查命令应答以确认操作结果。
