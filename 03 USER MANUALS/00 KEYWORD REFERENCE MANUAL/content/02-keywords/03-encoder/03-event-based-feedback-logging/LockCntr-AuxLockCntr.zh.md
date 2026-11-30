---
summary: 对数字事件进行计数，并作为反馈记录历史数组的索引。
last_updated: '2026-11-30'
doc_revision: '2026.06'
language: zh-CN
---
# LockCntr/AuxLockCntr

对数字事件进行计数，并作为反馈记录历史数组的索引。

## 概述

`LockCntr` 跟踪自记录被武装以来捕获的触发事件数量，触发事件由 [LockSrc](LockSrc-AuxLockSrc.md) 定义。它同时充当历史数组 [LockValTable](LockValTable-LockValTabB.md) / [LockTimeTable](LockTimeTable-LockTimeTabB.md)（及其 B 表）的运行索引。每次捕获一个触发事件时，`LockCntr` 递增 1（处于同一控制周期内的边沿见下文）。`AuxLockCntr` 是其辅助编码器对应项。

当记录（[LockEn](LockEn-AuxLockEn.md)）从禁用状态被启用时，`LockCntr` 复位为 `0`。它是可写的，因此你可以预置它，使历史数组从所选索引处开始填充，或将其复位以从表的开头开始覆盖。

## 工作原理

每次触发事件发生时，固件首先递增 `LockCntr`，然后将捕获的位置（[LockVal](LockVal-AuxLockVal.md)）和已逝周期时间存入历史数组中索引为 `LockCntr` 的位置。由于计数器是预递增的，第一个事件落在索引 `1`（索引 `0` 未使用），这就是数组为 1 索引的原因。

### 表容量（取决于产品）

历史数组中可存储的事件数量取决于产品：

| 产品系列 | LockValTable / LockTimeTable | LockValTabB / LockTimeTabB | 可存储事件总数 |
|---|--:|--:|--:|
| Standalone | 50 | 50 | 100 |
| Central-i | 65000 | 65000 | 130000 |

当 `LockCntr` 处于第一个表的容量范围内时，事件存储在 [LockValTable](LockValTable-LockValTabB.md) / [LockTimeTable](LockTimeTable-LockTimeTabB.md) 中；一旦超出该范围，记录将继续存入 B 表（[LockValTabB](LockValTable-LockValTabB.md) / [LockTimeTabB](LockTimeTable-LockTimeTabB.md)）。一旦**两个**表都已存满，历史记录停止，但 `LockCntr` 和 [LockVal](LockVal-AuxLockVal.md) 在此后每个事件时仍继续更新——因此即使在缓冲区耗尽之后，计数器和最新捕获值仍保持实时有效。

`LockCntr` 本身是一个 32 位计数器，在任何实际运行中都不会回绕；受上述容量限制的是*表索引*。

### 单次锁存捕获的限制

以下限制适用于未启用远端 FIFO 的路径。协商启用 FIFO 后，同一控制周期内的多个边沿可以作为独立位置排队，再由固件在后续周期逐步读出。远端容量、传输吞吐量和溢出仍限制采集能力，请参阅 [LockLost](LockLost.md)。

该计数器每个控制周期处理一次，且每个周期最多记录一次捕获。硬件仅保留该周期中最近捕获的位置，因此处于同一控制周期内的边沿共用一次捕获。

在 Central-i 主站上，如果在单个控制周期内发生多个触发边沿，`LockCntr` 前进一个并记录最后一个边沿的位置，同时 [LockLost](LockLost.md) 前进一个。该周期内较早的边沿不会被单独计数或存储。不带 `LockLost` 的 Central-i 固件会忽略这样的周期：`LockCntr` 不会前进。如果某个边沿到达时，上一个边沿的位置仍在读取中，则该边沿会在之后被读取，并作为独立条目记录，`LockLost` 不变；如果在进行第二次读取之前又出现一个边沿，则 `LockLost` 加一。

在一次电机未使能的台架测试中，AGM800 与 AGA101 远端通过内部信号路径接收了四个触发边沿。在该次测试的固件和单锁存配置下，边沿间隔为 100 µs 时，`LockCntr` 记录了两次捕获；分别以 200、500、1000 和 2000 µs 为间隔测试时，四个边沿均被记录。如果应用要求每个边沿都对应一个独立的位置，请在实际配置下按预期的最短边沿间隔验证捕获结果。

## 示例

```text
ALockCntr            ; read the number of events captured so far
ALockCntr=0          ; reset the history-array index (overwrite from the start)
```

## 另请参阅

- [LockEn](LockEn-AuxLockEn.md) — 启用记录；将 `LockCntr` 复位为 0
- [LockSrc](LockSrc-AuxLockSrc.md) — 定义使 `LockCntr` 递增的触发事件
- [LockLost](LockLost.md) — 统计 Central-i 主站上未能单独成为一次捕获的锁存采样
- [LockValTable](LockValTable-LockValTabB.md) / [LockTimeTable](LockTimeTable-LockTimeTabB.md) — 以 `LockCntr` 为索引的历史数组
