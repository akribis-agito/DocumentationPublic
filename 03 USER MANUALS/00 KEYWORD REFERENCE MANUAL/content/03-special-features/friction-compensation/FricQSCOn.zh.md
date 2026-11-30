---
keyword: FricQSCOn
summary: 使能象限切换补偿（在换向和起动时施加起动补偿电流）。
availability:
- ci-master
can_code: 938
attributes:
  access: rw
  scope: axis
  flash: true
  type: scalar
  array_size: 1
  data_type: int32
  ok_in_motion: true
  ok_motor_on: true
  units: none
  range:
  - 0
  - 1
  default: 0
  scaling: 1.0
  implemented: final
overrides: {}
last_updated: '2026-11-30'
doc_revision: '2026.11'
language: zh-CN
---
# FricQSCOn

使能象限切换补偿（在换向和起动时施加起动补偿电流）。

## 概述

`FricQSCOn` = 1 时，轴每次起动或换向都会叠加一个短暂的起动补偿电流。适用于 AGM800 和 AGM800-EC（central-i v5）。默认值为 0（关闭）。

## 工作原理

当速度反馈朝新的方向离开死区（[FricVBandPos](FricVBandPos.md) / [FricVBandNeg](FricVBandNeg.md)），并经过保持时间 [FricQSCHold](FricQSCHold.md) 后，环节叠加一个约为 |[FricIStatPos](FricIStatPos.md)| − |[FricIPos](FricIPos.md)|（或负方向对应值）的补偿电流，并按时间常数 [FricQSCTime](FricQSCTime.md) 衰减。补偿电流仅补足起动电流与滑动摩擦补偿电流的幅值差；滑动电平由所选的 [FricMethod](FricMethod.md) 提供。

补偿电流叠加在方法 0、2、3 和 4 上。方法 1 和 5 已包含起动电平，因此不叠加。补偿电流属于该环节的输出，因此同样受 [FricLim](FricLim.md) 钳位。

## 示例

```text
AFricQSCOn=1       ; 叠加起动补偿电流
```

## 另请参阅

- [FricQSCTime](FricQSCTime.md)
- [FricQSCHold](FricQSCHold.md)
- [摩擦前馈](00-overview.md)
