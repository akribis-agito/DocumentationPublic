---
summary: 存储每个已记录数字事件的控制器周期时间的历史数组。
last_updated: '2026-10-10'
doc_revision: '2026.06'
language: zh-CN
---
# LockTimeTable/LockTimeTabB

> **AGM800-EC、AGD155-EC、AGD156-EC、AGD101-EC** — 这些产品的经过时间应按 **16,000 个控制周期/s（每周期 62.5 µs）** 计算。下文的 16,384 Hz 时间换算和示例描述 16,384 Hz 产品。 参见 [16,000 Hz 下的时间与单位](../../01-system/03-timing/AGM800-EC-units.zh.md)。

存储每个已记录数字事件的控制器周期时间的历史数组。

## 概述

`LockTimeTable` 和 `LockTimeTabB` 以计时器启动后经过的控制周期数记录各触发事件的时间。当 [LockEn](LockEn-AuxLockEn.md) 从禁用变为使能时，已逝周期计时器复位为 0。计时器通常在记录使能时启动，并在每个控制周期递增一次。对于固件 5.3.0 及更高版本中的 C28346 以及 C28388 的 A 轴，使用 `LockEn` 时，计时器改在选通配置完成后的第二次控制中断启动，此时捕获门打开。时间戳不计入等待使能的时段。它们是位置历史数组 [LockValTable](LockValTable-LockValTabB.md) / `LockValTabB` 的时间戳对应项，在相同的索引 [LockCntr](LockCntr-AuxLockCntr.md) 处写入。当 `LockTimeTable` 填满时，记录继续写入 `LockTimeTabB`。

要将存储值转换为秒，需乘以控制周期时间（控制采样间隔）。在标准产品上，控制环以 16384 Hz 运行，因此每个计数为 1/16384 s ≈ 61.035 µs；在快速采样产品上，它以 65536 Hz 运行，因此每个计数为 1/65536 s ≈ 15.259 µs。例如，标准产品上存储值为 1000 对应于计时器启动后 1000 × 61.035 µs ≈ 61.0 ms。

时间戳本身就是经过周期计数，因此其分辨率恰好为一个控制周期。在不同周期捕获的两个事件总是至少相差一个计数，而一个事件的时间戳反映的是它被处理的那个周期，而非触发边沿的精确子周期时刻。由于每个控制周期最多记录一个事件（见 [LockCntr](LockCntr-AuxLockCntr.md)），落在同一周期内的任何触发边沿共享该单一时间戳。

## 工作原理

两个数组均为 1 索引。每次事件时，固件递增 [LockCntr](LockCntr-AuxLockCntr.md) 并将计时器写入由该计数器选择的数组。容量因产品而异：独立式产品上每个数组容纳 50 个条目，Central-i 产品上容纳 65000 个条目。

**独立式**（50 + 50 = 100 个事件）：

| 条件 | 使用的数组 | 对应索引 |
|:--:|:--:|:--:|
| $1 \leq \text{LockCntr} \leq 50$ | LockTimeTable | $\text{LockCntr}$ |
| $51 \leq \text{LockCntr} \leq 100$ | LockTimeTabB | $\text{LockCntr} - 50$ |

**Central-i**（65000 + 65000 = 130000 个事件）：

| 条件 | 使用的数组 | 对应索引 |
|:--:|:--:|:--:|
| $1 \leq \text{LockCntr} \leq 65000$ | LockTimeTable | $\text{LockCntr}$ |
| $65001 \leq \text{LockCntr} \leq 130000$ | LockTimeTabB | $\text{LockCntr} - 65000$ |

一旦两个数组都填满，时间戳记录停止，而 [LockCntr](LockCntr-AuxLockCntr.md) 和 [LockVal](LockVal-AuxLockVal.md) 继续更新。

## 示例

在 Central-i 产品上，当某个事件触发记录且 `LockCntr` 达到 70000 时，`LockTimeTabB[5000]` 存储经过周期时间。在独立式产品上，当 `LockCntr` 达到 70 时，使用 `LockTimeTabB[20]`。

```text
ALockTimeTable[1]    ; read the time stamp (in control cycles) of the first captured event
```

## 另请参阅

- [LockValTable](LockValTable-LockValTabB.md) —— 位置历史数组（相同的索引方案）
- [LockCntr](LockCntr-AuxLockCntr.md) —— 用作数组索引的事件计数器
- [LockEn](LockEn-AuxLockEn.md) —— 使能记录；复位经过周期计时器
