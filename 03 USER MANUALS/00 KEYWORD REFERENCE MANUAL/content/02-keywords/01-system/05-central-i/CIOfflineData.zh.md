---
keyword: CIOfflineData
summary: 所选轴的离线寄存器请求和结果。
availability:
- controller
- ci-master
can_code: 501
attributes:
  access: rw
  scope: axis
  flash: true
  type: array
  array_size: 6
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
last_updated: '2026-05-28'
doc_revision: '2026.06'
language: zh-CN
---
# CIOfflineData

所选轴的离线寄存器请求和结果。

## AGM800 / AGM800-EC

在 AGM800 和 AGM800-EC 上，先将请求写入所选轴的 [CIOfflineData](CIOfflineData.zh.md)，再执行 `CIOfflineSend`。命令通过邮箱 2 访问远端寄存器，等待本次请求完成后返回。

| 下标 | 含义 |
|---|---|
| [1] | 消息类型：0 为读取，1 为写入 |
| [2] | 远端寄存器地址 |
| [3] | 要写入的值 |
| [4] | 上一次成功读取的值 |
| [5] | 事务结果：0 为成功，非零为远端或本地错误 |

先检查命令应答和 `CIOfflineData[5]`。只有读取成功时，`CIOfflineData[4]` 才会更新。读取失败时，该字段保留上一次成功读取的值。

执行 [CIOfflineSend](CIOfflineSend.zh.md) 发送请求。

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
