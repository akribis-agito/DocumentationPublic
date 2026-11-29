---
keyword: ExtCurrCmdVal
summary: 只读数组，报告实际发送给数字 SPI 外部驱动器的每相 DAC 代码。
availability:
- controller
- ci-master
can_code: 868
attributes:
  access: ro
  scope: axis
  flash: false
  type: array
  array_size: 3
  data_type: int32
  ok_in_motion: true
  ok_motor_on: true
  units: none
  range:
  - -1
  - 65536
  default: 32768
  scaling: 1.0
  implemented: final
overrides: {}
last_updated: '2026-11-24'
doc_revision: '2026.11'
language: zh-CN
---
# ExtCurrCmdVal

只读数组，报告实际发送给数字 SPI 外部驱动器的每相 DAC 代码。

当轴设为数字 SPI 放大器模式（[AmpType](../../02-motor-and-amplifier/AmpType.zh.md) = 8）时，可用以下命令查看 A 轴两相的输出指令。

```text
AExtCurrCmdVal[1]
AExtCurrCmdVal[2]
```

索引 1 为 A 相，索引 2 为 B 相。读数是发送给放大器的指令，范围为 0 至 65535 个计数。相电流指令及其偏置均为零时，读数为 32768。有关各相指令偏置，参见 [ExtAmpConfig](ExtAmpConfig.zh.md)。
