---
keyword: EmulRat
summary: 反馈编码器计数与仿真输出上发出的正交脉冲之间的比值。
availability:
- controller
- ci-master
can_code: 69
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
  - -65536
  - 65536
  default: 0
  scaling: 1.0
  implemented: final
overrides: {}
last_updated: '2026-12-13'
doc_revision: '2026.12'
language: zh-CN
---
# EmulRat

反馈编码器计数与仿真输出上发出的正交脉冲之间的比值。

## 概述

`EmulRat` 设置反馈编码器计数与编码器仿真接口上发出的 A/B 正交脉冲之间的分频比。它使仿真输出能够匹配下游设备所期望的分辨率，其符号则选择仿真信号的计数方向。它与 [EmulFilter](EmulFilter.md)（输出滤波）和 [EmulIndexType](EmulIndexType.md)（索引脉冲类型）协同工作，并与由 [EncRes](../01-general-settings/EncRes.md) 设置的反馈分辨率相关。它是轴相关参数，保存至闪存，并可在电机使能或运动中更改。范围为 -65536 至 65536。

## 工作原理

`EmulRat` 由仿真硬件应用。写入该关键字会对每个轴的仿真因子和 A/B 相序进行编程：

| `EmulRat` | 仿真因子 | A/B 相位（方向） |
|---|---|---|
| > 0 | `EmulRat − 1` | 正常 |
| 0 | `0`（行为与因子 1 相同） | 正常 |
| < 0 | `−EmulRat − 1` | 反向（A 与 B 互换） |

硬件每经过 (factor + 1) 个内部计数发出一个正交边沿，因此正的 `EmulRat = N` 将反馈分频 N。值为 0 时退化为与 `EmulRat = 1` 相同的行为（因子 0 —— 直通）。负值使用其绝对值作为分频比，同时反转 A/B 相位，从而使下游设备处的表观计数方向反向。

在较旧的硬件版本上，仿真输出还必须多路复用到差分输出引脚上（选择仿真输出还是普通差分输出）；在当前版本上，输出多路复用作为同一次写入的一部分按轴进行配置。在这些较旧版本上，`EmulRat = 0` 是一种特殊情况：它不发出直通仿真信号，而是将引脚切换回普通差分输出（关闭仿真）。在当前版本上，`EmulRat = 0` 保持仿真启用，并采用如上所示的因子 1（直通）行为。

![编码器仿真 A/B/Z 波形：当 EmulRat = 4 时，硬件每 4 个反馈计数发出一个 A/B 正交边沿，因此下游设备看到的是反馈分辨率的四分之一](emul-rat-waveform.svg)

**示例计算。** 对于一台旋转电机，[EncRes](../01-general-settings/EncRes.md) = 10000 counts/revolution 且 `EmulRat = 4`，仿真输出每 4 个反馈计数发出一个 A/B 正交边沿。每转即为 `10000 / 4 = 2500` 个 A/B 边沿（≈ 625 个完整 A/B 周期）。设置 `EmulRat = -4` 保持相同的 1:4 比值，但互换 A/B，因此下游设备以相反方向计数。

## Central-i 编码器仿真

在 AGM800 或 AGM800-EC 主站上（固件 5.3.0 及更高版本），`EmulRat` 还驱动所连接 Central-i 远程单元上的编码器仿真。仅当远程单元报告该能力时才适用：FEATURES 字 4 的位 0，即 [CIIdentity](../../01-system/05-central-i/CIIdentity.md)`[28]` 的位 0。其他远程单元保持不变，主站不会向其写入任何内容。

- **设置。** 主站将 `EmulRat` 与 [VEncOn](../06-virtual-encoder/VEncOn.md) 作为一个设置一起发送。写入任一关键字时应用，并在每次连接和重新连接时再次应用。
  - 分频数为 `|EmulRat|`，0 按 1 处理。
  - 当 `VEncOn = 0` 时，远程单元将其物理主编码器以 A quad B 形式按该分频数分频后重新输出。负值互换 A 与 B。
  - 当 `VEncOn = 1` 时，无论 `EmulRat` 的符号如何，虚拟编码器信号对都不会互换。
  - 当 [EventLoad](../../18-event-generation/EventLoad.md) 运行占有远程单元的输出时，写入任一关键字都会被接受，但要到该运行结束后才生效。
- **输出。** 仿真的 A 与 B 是远程单元 [DOutSelect](../../05-inputs-outputs/05-digital-outputs/DOutSelect.md) 的选择器 8（A）与 9（B），因此可将其路由到任意输出。
  - 没有仿真的索引（Z）输出。
  - [EmulFilter](EmulFilter.md) 与 [EmulIndexType](EmulIndexType.md) 在 Central-i 上不适用。
- **VEncOn = 1。** 选择器 8/9 与以前一样输出虚拟编码器。
- **默认行为。** 在默认的 `VEncOn = 0` 下，连接后选择器 8/9 仿真主编码器（`EmulRat = 0` 即 1:1）。若要在其上保留虚拟编码器，请设置 `VEncOn = 1`。
- **源。** 远程单元的主编码器必须是增量 A quad B（[EncType](../01-general-settings/EncType-AuxEncType.md) `1` 且 [EncSubType](../01-general-settings/EncSubType-AuxEncSubType.md) `0`）。
  - 对于其他编码器类型，设置仍会应用且不记录错误，但远程单元将 A 与 B 保持为低电平。
  - 当 `EncType` 选择 A quad B 时，主站重新应用该设置，输出随即开始，无需再次写入。
  - `EncType` 与 `EmulRat`/`VEncOn` 的写入顺序无关紧要。
- **链路丢失。** 仿真期间若链路丢失，A 与 B 保持为低电平，直到主站在重新连接时重新应用该设置。
- **路由变更。** 对于任何涉及仿真的变更（变更前或变更后 `VEncOn = 0`），以及连接后的首次应用，主站会短暂取消分配路由到 8/9 的输出，并在远程单元确认新设置后恢复。
- **错误。** 如果远程单元未确认用户写入的设置，主站在 [ErrLog](../../07-status-and-faults/ErrLog.md) 中记录错误 151。当该变更涉及仿真时，路由到 8/9 的输出保持未分配，期间写入的 [DOutSelect](../../05-inputs-outputs/05-digital-outputs/DOutSelect.md) 也将 8/9 作为未分配应用。关键字写入本身仍会被接受，并保存该值。并非由用户写入触发的应用失败（例如连接时）不记录任何错误。失败的应用会在下一次连接时，或在下一次写入 `EmulRat`、`VEncOn` 或主编码器配置时重试。

## 示例

```text
AEmulRat=4           ; one quadrature step per 4 feedback counts, normal direction
AEmulRat=-4          ; same 1:4 ratio, reversed emulated direction
AEmulRat=1           ; pass-through (one emulated step per feedback count)
AEmulRat             ; query the configured ratio
```

## 另请参阅

- [EmulFilter](EmulFilter.md) —— 应用于仿真输出的滤波器
- [EmulIndexType](EmulIndexType.md) —— 仿真输出上的索引脉冲类型
- [EncRes](../01-general-settings/EncRes.md) —— 反馈编码器分辨率
