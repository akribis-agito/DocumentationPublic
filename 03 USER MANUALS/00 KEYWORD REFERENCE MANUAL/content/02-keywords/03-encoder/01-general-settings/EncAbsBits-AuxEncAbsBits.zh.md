---
summary: 绝对式编码器读数的位数。
last_updated: '2026-12-16'
doc_revision: '2026.12'
language: zh-CN
---
# EncAbsBits/AuxEncAbsBits

绝对式编码器读数的位数。

## 概述

`EncAbsBits` 定义从绝对式编码器读取的单圈加多圈字的位数。它仅在编码器类型（[EncType](EncType-AuxEncType.md)）为绝对式编码器时适用——EnDat 2.2（`EncType=3`）、BiSS-C（`EncType=6`）或 Tamagawa（`EncType=8`）。该位数告知控制器（以及编码器接口硬件）绝对字的宽度，从而确定原始读数的无符号范围及其回绕点。`AuxEncAbsBits` 是辅助编码器对应项，工作方式相同。

范围 12–45 位，默认 22。

## 工作原理

`EncAbsBits` 在两处被使用。

**1. 它配置编码器接口硬件。** 当写入 `EncAbsBits`（或编码器类型）时，固件以 `EncAbsBits − 1` 对接口进行编程：

- 在独立控制器上，它将 `EncAbsBits − 1` 写入编码器长度寄存器。
- 在 central-i 上，它构建一个配置字，其低 6 位保存 `EncAbsBits − 1`，并在下一字节中携带协议选择器（BiSS-C / EnDat），然后将其发送至远程编码器接口。由于只有 6 位承载长度，尽管关键字范围止于 45，硬件可编程宽度上限为 64 位。

**2. 它定义累加位置时所用的回绕模数。** 每个控制周期，绝对读数会被转换为增量差值，固件需要知道无符号字回绕的值。该模数在写入 `EncAbsBits` 或 [EncAbsMB](EncAbsMB-AuxEncAbsMB.md) 时一次性预先计算，公式为

$$\text{ReadingCycle} = 2^{\,\text{EncAbsBits} - \text{EncAbsMB}}$$

`ReadingCycle` 是掩码后绝对字的一整圈大小。如果 `EncAbsBits ≥ 32`，该值超出其 32 位存储范围，固件将 `ReadingCycle` 设为 0。参见 [32 位字](#32-位字)。

每个控制周期，原始读数首先右移 [EncAbsMB](EncAbsMB-AuxEncAbsMB.md) 位，然后进行方向处理，再进行累加；当掩码读数越过其顶部或底部四分之一回绕时，相邻周期之间的差值会以 ±`ReadingCycle` 修正。因此 `EncAbsBits` 间接设定了回绕窗口的两端。

控制器假定的绝对字位布局为：

![绝对式编码器字位布局](EncAbsBits-layout.svg)

完整字宽为 `EncAbsBits`。最低的 `EncAbsMB` 位被丢弃；剩余的是有意义的位置。高位作为多圈计数，低位作为单圈（一转之内）位置——有关多圈拆分参见 [EncAbsMB](EncAbsMB-AuxEncAbsMB.md)。控制器将其视为一个连续的字：它**不**单独解码多圈和单圈两部分，并且 `EncAbsMB` 是要丢弃的低位计数，而非选择编码器携带多少多圈位的选择器。如果编码器报告的单圈分辨率超过你想要累加的范围，可增大 `EncAbsMB`；高/低命名只是对掩码字中圈边界落点的描述。

在无刷电机上更改 `EncAbsBits` 会使换相失效（计数到电角度的映射发生变化），因此控制器会标记必须重新进行换相。

### 32 位字

32 位字在量程中点达到 2^31 计数（每计数 1 nm 时为 2147.48 mm）。上半段如何读取取决于产品和固件：

| 产品 | 原始字为 2^31 或以上时的上电位置 |
|---|---|
| AGM800 和 AGM800-EC，含无符号字修复的固件（见发布说明） | 按无符号字读取，与运动到该处后的位置相同 |
| AGM800 和 AGM800-EC，更早的固件 | 偏低 2^32 计数：该字按有符号数读取 |
| 独立控制器 | 该字按有符号数读取；位置为 32 位 |

使用含修复的固件时：

- 无论 `EncAbsMB` 取何值，位置在跨越 2^31 和编码器自身回绕点（从 2^32 − 1 到 0）时都连续计数。
- 该字本身每 2^32 计数仍会重复。如果行程跨越编码器自身的回绕点，在其两侧上电得到的位置相差一整个字。安装或预设编码器时，应使行程不跨越回绕点。
- [EncDir](EncDir-AuxEncDir.md) 为反向时，由于 `ReadingCycle` 为 0，读数为该字的负值。
- [EncAbsVal](EncAbsVal-AuxEncAbsVal.md) 是有符号 32 位值，因此当 `EncAbsMB` 为 0 时，从 2^31 计数起仍读为负数。

> [!warning]
> 升级到含修复的固件后，凡是停在原始字为 2^31 或以上处的轴，上电位置都会移动 2^32 计数（移除低位时为 2^(32 − `EncAbsMB`)）。升级前，请检查 `EncAbsBits = 32` 的轴的 [EncAbsOff](EncAbsOff-AuxEncAbsOff.md)、软件限位和示教点。

### BiSS-C 帧与读取周期

对于 BiSS-C 编码器（`EncType=6`），`EncAbsBits` 数据字段是控制器从编码器时钟读出的较大串行帧内的一个字段。每个周期主机发送一个时钟脉冲串，编码器按顺序返回：一个应答位、一个起始位、一个 CDS（控制数据）位、绝对位置字、两个错误/告警状态位，以及一个 CRC。位置字宽为 `EncAbsBits`，并以最高有效位优先传输。`EncAbsBits` 告知控制器数据字段在何处结束、尾随的状态位和 CRC 位在何处开始，因此错误的位数会使整个读数错帧。两个错误/告警位以及失败的 CRC 通过 [EncStatReg](EncStatReg.md) 呈现给上位机。

固件累加已处理绝对读数之间的变化，而不是将编码器当作增量计数器。每个控制周期并不保证有新的有效绝对测量值：远程设备可能保留之前的字，传输可能拒绝帧，错误处理也可能预测位置。保留反馈行为请参见 [EncAbsVal](EncAbsVal-AuxEncAbsVal.md)，诊断限制请参见 [EncStatReg](EncStatReg.md)。

启动窗口内，累加反馈位置根据已处理的绝对读数加上 [EncAbsOff](EncAbsOff-AuxEncAbsOff.md) 进行初始化。此倒计时不确认样本是否有效，因此本身不能证明机器位置正确。例外：在 AGM800 和 AGM800-EC 上，活动的标准 AMP 主 Tamagawa 反馈在 [EncAbsErrTime](../07-absolute-encoder/EncAbsErrTime.md) `>= 0` 时不在倒计时期间初始化，而是保持先前位置；倒计时结束后，只有本控制周期新通过 Central-i CRC1 检查、且质量位全部清零的回复，才将位置设为绝对读数加 `EncAbsOff`。

### 辅助编码器（AuxEncAbsBits）

`AuxEncAbsBits` 以完全相同的方式配置辅助绝对式编码器。它为辅助累加路径提供相同的 `2^(AuxEncAbsBits − AuxEncAbsMB)` 回绕模数，并在 central-i 上提供辅助远程编码器配置字。

## 示例

```text
AEncAbsBits=26          ; 26-bit absolute encoder
AEncAbsBits             ; query the configured bit count
AAuxEncAbsBits=22       ; auxiliary absolute encoder is 22-bit
```

## 另请参阅

- [EncType](EncType-AuxEncType.md) — 编码器类型；`EncAbsBits` 适用于绝对式编码器（3、6、8）
- [EncAbsMB](EncAbsMB-AuxEncAbsMB.md) — 去除的低位；与 `EncAbsBits` 共同确定回绕模数
- [EncAbsOff](EncAbsOff-AuxEncAbsOff.md) — 上电时加到读数上的偏置
- [EncAbsVal](EncAbsVal-AuxEncAbsVal.md) — 处理后的绝对读数（经掩码和方向处理）
- [Pos](../../10-motion/01-kinematics-status/Pos.md) — 上电时由绝对读数播种的反馈位置
