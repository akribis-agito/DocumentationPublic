---
keyword: PDEndTime
summary: PDPos 和位置参考停止变化后的到位检查延迟时间（ms）。
availability:
- controller
- ci-master
can_code: 414
attributes:
  access: rw
  scope: axis
  flash: true
  type: scalar
  array_size: 1
  data_type: int32
  ok_in_motion: true
  ok_motor_on: true
  units: scaling
  range:
  - 0
  - 163840
  default: 16
  scaling: 16.384
  implemented: final
overrides:
  agd155-ec:
    range:
    - 0
    - 160000
    scaling: 16.0
  agd155-ec-var34:
    range:
    - 0
    - 160000
    scaling: 16.0
  agd155-ec-var34-3:
    range:
    - 0
    - 160000
    scaling: 16.0
  agd156-ec:
    range:
    - 0
    - 160000
    scaling: 16.0
  agd101-ec-34a:
    range:
    - 0
    - 160000
    scaling: 16.0
  agd101-ec-17a:
    range:
    - 0
    - 160000
    scaling: 16.0
  agm800-ec:
    range:
    - 0
    - 160000
    scaling: 16.0
last_updated: '2026-10-10'
doc_revision: '2026.11'
language: zh-CN
---
# PDEndTime

> **AGM800-EC、AGD155-EC、AGD156-EC、AGD101-EC** — 此关键字仍以毫秒为单位。这些产品按 **16 个采样/ms**（每采样 62.5 µs）换算，必要时进行整数舍入。下文的 16.384 个采样/ms 计算适用于 16,384 Hz 产品。各产品的内部采样数范围和默认值应以控制器元数据为准。 参见 [16,000 Hz 下的时间与单位](../../01-system/03-timing/AGM800-EC-units.zh.md)。

PDPos 和位置参考停止变化后的到位检查延迟时间（ms）。

## 概述

`PDEndTime` 是脉冲方向输入和生成的位置参考均停止变化后，控制器开始检查到位状态 [InTargetStat](../05-motion-status/InTargetStat.md) 之前必须等待的时间，单位为毫秒。由于直接和间接脉冲方向运动只要持续接收指令就会保持运动状态，此延迟可防止在脉冲流短暂暂停时过早报告到位。该延迟适用于直接（[MotionMode](../02-motion-configuration/MotionMode.md) = 3）和间接（`MotionMode` = 4）P/D 运动。

## 工作原理

到位检查在 P/D 运动期间每个控制周期运行一次：

- 当 P/D 增量和参考微分均为零时，内部计数器递增。一旦达到 `PDEndTime`，到位检查开始（`InTargetStat` 从"运动中"切换至"等待目标时间"，然后按常规评估 [InTargetTol](../05-motion-status/InTargetTol.md)/`InTargetTime`）。
- 如果输入或参考*任一*再次变化，计数器重置为 0，`InTargetStat` 返回"运动中"。

`PDEndTime` **在内部以控制采样数存储**，但与上位机**以毫秒交换**：该关键字具有采样数到毫秒的缩放（16.384 采样/ms），因此读写时使用 ms，而比较计数器以采样数计数。默认内部值为 16 采样（≈ 1 ms）；最大值为 10 s。

## 示例

```text
APDEndTime=1         ; wait ~1 ms of no change before checking settling (default)
APDEndTime=50        ; wait 50 ms of no change
APDEndTime          ; read the current value (ms)
```

## 另请参阅

- [InTargetStat](../05-motion-status/InTargetStat.md) — 在此延迟后检查的到位状态
- [PDPos](PDPos.md) — 其变化（通过 P/D 增量）重置计时器的计数器
- [MotionMode](../02-motion-configuration/MotionMode.md) — 适用于直接（3）和间接（4）P/D 运动
