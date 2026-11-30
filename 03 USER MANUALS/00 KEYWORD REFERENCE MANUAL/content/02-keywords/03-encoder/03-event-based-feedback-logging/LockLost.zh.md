---
keyword: LockLost
summary: 统计在 Central-i 主站上未能单独成为一次捕获的锁存采样。
availability:
- ci-master
can_code: 918
attributes:
  access: ro
  scope: axis
  flash: false
  type: scalar
  array_size: 1
  data_type: int32
  ok_in_motion: true
  ok_motor_on: true
  units: none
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
# LockLost

统计在 Central-i 主站上未能单独成为一次捕获的锁存采样。

## 概述

`LockLost` 是与 [LockCntr](LockCntr-AuxLockCntr.md) 配套的只读计数器。`LockCntr` 统计已捕获的位置；`LockLost` 统计其位置无法被单独捕获的触发采样，原因包括单次锁存捕获合并、读取失败、积压丢弃或远端 FIFO 溢出。在一连串触发边沿之后，请同时读取两者：`LockLost` 不为零，表示即使 `LockCntr` 已前进，[LockValTable](LockValTable-LockValTabB.md) / [LockTimeTable](LockTimeTable-LockTimeTabB.md) 中仍缺少部分边沿。

当记录（[LockEn](LockEn-AuxLockEn.md)）从禁用状态被启用时，`LockLost` 与 `LockCntr` 一同复位为 `0`。它按轴设置，为 32 位，不保存至闪存，仅在 Central-i 主站上可用。

## 单次锁存路径

本节适用于无法使用或已关闭 FIFO 捕获的情况。

远程单元每个控制周期（约 61 µs）对触发采样一次。它锁存该周期内最后一个边沿的位置，不保留其他信息，因此同一周期内较早边沿的位置无法恢复。包含两个或更多边沿的周期会作为错误采样上报给主站。主站通过离线邮箱读取所保留的位置，这需要若干个控制周期才能得到应答，而在此期间到达的边沿会替换下一次读取将返回的位置。

遇到下列任一采样时，`LockLost` 前进一个：

| 情形 | `LockCntr` | `LockLost` |
|---|---|---|
| 一个控制周期内有一个边沿 | +1 | 0 |
| 一个控制周期内有两个或更多边沿 | +1，位置为最后一个边沿的位置 | +1 |
| 上一个边沿的读取尚未完成时到达一个边沿 | 该读取得到应答后 +1（该边沿在之后被读取，并作为独立条目记录） | 0 |
| 上一个边沿的读取正排在表事件之后等待，或正等待重试时到达一个边沿 | 该读取得到应答后 +1，位置为较后边沿的位置 | +1 |
| 后续读取仍在等待时又出现一个边沿 | 该边沿本身不使其变化，它与后续读取共用一次捕获 | +1 |
| 读取尚未完成时出现包含多个边沿的控制周期 | 后续读取得到应答后 +1 | +1 |
| 远程未返回位置，或未在规定时间内应答 | 0 | +1 |
| 绝对式或 SinCos 主编码器，一个控制周期内有两个或更多边沿 | +1，位置为该周期读取到的位置 | +1 |

`LockLost` 统计的是控制周期而非边沿：包含四个边沿的周期使 `LockCntr` 加一、`LockLost` 加一。该周期捕获的位置是最后一个边沿的位置。

[LockTimeTable](LockTimeTable-LockTimeTabB.md) 记录的是读取到该位置的控制周期，因此在上一次应答之后才被读取的边沿记录的是那个较晚的周期，而不是该边沿本身所在的周期。

在一次电机未使能的台架测试中，AGM800 与 AGA101 远端通过内部信号路径接收了四个触发边沿。在该次测试的固件和单锁存配置下，边沿间隔为 100 µs 时，`LockCntr` 记录了两次捕获；分别以 200、500、1000 和 2000 µs 为间隔测试时，四个边沿均被记录。如果应用要求每个边沿都对应一个独立的位置，请在实际配置下按预期的最短边沿间隔验证捕获结果。

## 启用锁存 FIFO 时

以锁存 FIFO 构建的 Central-i 固件（编译开关 `CFG_CI_LOCK_FIFO = 1`，AGM800 和 AGM800-EC 从固件 5.3.0-rc6 起默认启用）会在具备 FIFO 的远程单元上读空其 FIFO，在 FIFO 容量和传输吞吐量允许的范围内，将保留的边沿作为独立捕获返回。使用 FIFO 时：

| 情形 | `LockCntr` | `LockLost` |
|---|---|---|
| 远程单元的 FIFO 溢出并丢弃边沿（本次 FIFO 使能后首次） | FIFO 保留的每个边沿 +1；主站继续读取 | +1，仅一次，与丢弃的边沿数量无关 |
| FIFO 恢复或重新使能之前再次溢出 | FIFO 保留的每个边沿 +1 | 0 |
| 仍有边沿在排队时以 [LockFifoKeep](LockFifoKeep.zh.md) = 0（默认值）禁用记录，或某次读取持续失败而清空 FIFO | 这些边沿不计 | 按丢弃的积压计数，限制见下文 |
| 仍有边沿在排队时以 `LockFifoKeep = 1` 禁用记录 | 禁用后读取的每个排队边沿 +1 | 队列读空后为 0；若读空过程中断（链路丢失、远程单元复位、编码器变更、读取持续失败或超出读空限制），按剩余积压计数 |

一次记录会话从 [LockEn](LockEn-AuxLockEn.md) 0 → 1 开始，到下一次该跳变为止。溢出后，捕获的序列存在缺口：`LockLost` 表明发生了溢出，但不表示丢弃了多少个边沿。

能读取远端状态时，积压计数使用远端精确值。链路丢失或远端复位后，当积压超过线上的饱和值 31 时，可能只能给出下限估计；状态延迟也会影响此诊断计数。`LockLost` 不是每个丢失边沿的精确审计值。

FIFO 时间戳及映射修正量由固件在观察积压时采样，多个捕获可共享同一组元数据。请参阅 [LockBMapTable](LockBMapTable-LockBMapTabB.md)。

连续读取失败后的自动恢复可以在 `LockEn` 仍为 1 时清空并重新使能 FIFO；之后再次溢出会再增加一次指示。因此，只增加一次的规则适用于两次 FIFO 使能之间，并不一定覆盖整个 `LockEn` 会话。

## 示例

```text
ALockLost            ; read the number of lock samples that were not captured on their own
ALockEn=0
ALockEn=1            ; LockCntr and LockLost both return to 0
```

## 另请参阅

- [LockCntr](LockCntr-AuxLockCntr.md) — 统计已捕获的位置，并作为历史数组的索引
- [LockEn](LockEn-AuxLockEn.md) — 启用记录；将 `LockLost` 复位为 0
- [LockSrc](LockSrc-AuxLockSrc.md) — 定义触发事件
- [LockValTable](LockValTable-LockValTabB.md) / [LockTimeTable](LockTimeTable-LockTimeTabB.md) — 历史数组
