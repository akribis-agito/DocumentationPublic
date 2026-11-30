---
keyword: PDFact
summary: 在累积至 PDPos 之前，应用于检测到的脉冲的缩放系数的分子。
availability:
- controller
- ci-master
can_code: 110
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
  - -16777215
  - 16777215
  default: 1000
  scaling: 1.0
  implemented: final
overrides: {}
last_updated: '2026-11-30'
doc_revision: '2026.11'
language: zh-CN
---
# PDFact

在累积至 PDPos 之前，应用于检测到的脉冲的缩放系数的分子。

## 概述

`PDFact` 是缩放系数的分子，该系数应用于检测到的脉冲数，然后进行符号修正并累积至内部计数器 [PDPos](PDPos.md)。它与分母 [PDFactDen](PDFactDen.md) 共同构成有理数比例 `PDFact / PDFactDen`，将输入脉冲计数转换为 `PDPos` 增量。这样，解码后的脉冲方向指令便可匹配所需的轴分辨率。

负的 `PDFact` 会反转脉冲计数的缩放方向。

## 工作原理

每个控制器周期内，累积至 [PDPos](PDPos.md) 的增量为：

```text
PDPos increment = (pulses this cycle) × PDFact / PDFactDen
```

在使用本机 P/D 输入的 v5 独立驱动器上，[PDEncDir](PDEncDir.zh.md) 为 1 时，`PDPos` 减去缩放后的增量；为 0 时则加上该增量。此设置不改变 `PDVel` 的符号。

**计数不会因舍入而丢失。** 由于 `PDFact/PDFactDen` 通常为小数，缩放后会产生余数；控制器将该余数带入下一个周期。因此随时间推移，累积的 `PDPos` 将精确匹配有理数缩放比例而不产生漂移——正是为了能精确跟踪该余数，`PDFact` 和 `PDFactDen` 才以独立整数的形式分别保存（而非合并为一个值）。

取值范围为 ±16,777,215。在 v5 独立驱动器上，如果 `PDFact` 为负且 `PDEncDir = 1`，两次反转相互抵消，`PDPos` 按原方向累加。

### 计算示例

步进主站发送每转 10 000 个脉冲；从轴配置为每转 4 000 个 PDPos 计数。所需缩放比例为 `4000 / 10000 = 2 / 5`。设 `PDFact = 2`，`PDFactDen = 5`。若主站以 50 kHz 的速率发送脉冲，则 `PDPos` 以 `50000 × 2/5 = 20000` 计数/秒的速率推进，恰好等于从轴的标称进给速率，且由于每个脉冲的 `2/5` 小数余数在每个周期都会被保留，因此不存在长期漂移。

## 示例

将缩放设置为每 4 个输入脉冲使 `PDPos` 前进 1 个计数，设 `PDFact = 1`，`PDFactDen = 4`：

```text
APDFact=1            ; numerator: 1 PDPos count
APDFactDen=4         ; denominator: per 4 input pulses
APDFact=1000         ; default numerator (with default PDFactDen=1000, ratio = 1)
APDFact             ; read the current numerator
```

## 另请参阅

- [PDFactDen](PDFactDen.md) — 缩放系数的分母
- [PDPos](PDPos.md) — 缩放结果累积至的计数器
- [PDEncDir](PDEncDir.zh.md) — 本机 P/D 输入的位置计数方向
