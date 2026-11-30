---
keyword: Print
summary: 用户程序语句，向上位机输出文本字符串。
availability:
- controller
- ci-master
can_code: 827
attributes:
  access: rw
  scope: non-axis
  flash: false
  type: scalar
  array_size: 1
  data_type: int32
  ok_in_motion: true
  ok_motor_on: true
  units: func
  range:
  - 0
  - 2147483647
  default: 0
  scaling: 1.0
  implemented: final
overrides: {}
last_updated: '2026-11-30'
doc_revision: '2026.11'
language: zh-CN
---
# Print

用户程序语句，向上位机输出文本字符串。

## 概述

`Print` 在用户程序运行时通过通信通道输出文本字符串，用于程序执行期间的状态或调试消息。它是非轴函数，不保存至闪存。仅在 Central-i（v5）上可用；在独立控制器上，`Print` 请求将返回"不支持"错误。

## 工作原理

`Print` 旨在从用户程序内部调用，而非作为上位机直接指令。程序编译时，每个打印字符串字面量存储在程序内存中；运行时，`Print` 语句将该字符串的地址传递给固件，固件格式化文本并将其送入打印消息队列。文本入队后，程序继续执行下一行。

上位机需连接推送/打印端口才能接收消息。AGM800 和 AGM800-EC 使用实际命令端口号加 10，默认值为 50010。参见 [EthernetPort](../../01-system/04-communication/EthernetPort.md)。

## 示例

```text
; 在用户程序内部
Print "Homing complete"      ; 向上位机发送状态消息
Print "Entering phase 2"     ; 跟踪程序执行了哪个分支
```

## 另请参阅

- [ProgRun](ProgRun.md) — 启动用户程序
- [ProgStat](ProgStat.md) — 用户程序运行状态
