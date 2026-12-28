---
keyword: AllStat
summary: AAMotion API 使用的以太网二进制多轴状态查询（正在被弃用）。
availability:
- controller
- ci-master
can_code: 420
attributes:
  access: rw
  scope: non-axis
  flash: false
  type: array
  array_size: 8
  data_type: int32
  ok_in_motion: true
  ok_motor_on: true
  units: func
  range:
  - 1
  - 2047
  default: 1
  scaling: 1.0
  implemented: final
overrides:
  ci-master:
    array_size: 4096
  agd155-af-2a06:
    array_size: 2
  agd155-af-2a10:
    array_size: 2
  agd155-ec:
    array_size: 2
  agd155-ec-var34:
    array_size: 2
  agd155-ec-var34-3:
    array_size: 2
  agd156-ec:
    array_size: 2
  agd101-ec-34a:
    array_size: 2
  agd101-ec-17a:
    array_size: 2
last_updated: '2026-06-02'
doc_revision: '2026.06'
language: zh-CN
---
# AllStat

AAMotion API 使用的以太网二进制多轴状态查询（正在被弃用）。

`AllStat` 是一个函数，它在单条消息中返回若干轴、若干状态类别的批量轴状态块。

## 概述

AAMotion API 调用 `AllStat` 函数，在一次往返中读取多个轴的多项状态。该函数支持两个 RS-232 端口、CAN 和以太网。AAMotion 使用的 **V1 以太网二进制**回复包含按大端字节序编码的 64 位值，各值以逗号分隔，回复以 `>` 结束。CAN 仍返回 32 位值，RS-232 则使用常规参数回复格式。

> **弃用：** `AllStat` 计划被弃用/改版。在新集成中请避免依赖它。

## 工作原理

![AllStat selectors](allstat-selectors.svg)

`AllStat` 接受两个选择器：

- **数组索引**是*轴掩码*——bit 0 选择 axis 1，bit 1 选择 axis 2，依此类推。函数会遍历每个置位的轴。
- **函数值**是*组掩码*——每一位选择一个状态组（见表）。函数会遍历每个置位的组。

对于每个请求的轴，以及其中每个请求的组，固件按组顺序遍历该组的固定属性列表，并将每个属性的当前值追加到回复中。值在追加前会按关键字的用户单位/缩放进行转换，与直接读取该关键字所返回的结果完全一致。支持普通参数（以及由返回值函数支持的参数）；纯函数型关键字的属性不受支持，会以错误 **178** 中止整个调用。超出范围的数组元素追加 `0`。

因此返回的值数量取决于所请求的轴和组——上位机必须了解下方的组布局才能解析该块。

### 状态组（函数值掩码）

| Bit | 组 | 内容（摘要） |
|-----|-------|--------------------|
| 0 (0x001) | Basic | MotorOn, InjectType, Pos, Vel, PosErr, VelErr, MotionStat, ConFlt, MotionReason, StatReg, LimitsStat, HomingStat, DInPort |
| 1 (0x002) | Important extras | 额外的 Vel 元素, MotorCurr, ScheduleSet, MotionSamples, InTargetStat, ComtStatus |
| 2 (0x004) | User-program | 每个程序线程的 ProgStat 和 ProgError |
| 3 (0x008) | Complex motion | FIFOStatus 和 CNCAStatus 元素 |
| 4 (0x010) | Central-i | CIStatus 元素（见 [CIStatus](../05-central-i/CIStatus.md)） |
| 5 (0x020) | Less-important extras | Ia/Ib, Id/Iq, Va/Vb/Vc, AInPort, VBus, VLogic, PwrTemp, MotorTemp, Time |
| 6 (0x040) | References | PosRef, VelRef, CurrRef, dPosRef, CNCAPosRef, CNCAdPosRef |
| 7 (0x080) | Lock & events | LockEn, LockCntr, LockVal, EventOn, EventCntr, EventNextPos, EventSelect |
| 8 (0x100) | User parameters | UserParam[1]–[5] |
| 9 (0x200) | Added extras | DInPortHigh, BoardTemp |
| 10 (0x400, 1024) | 力与重复状态 | `MotionSamples[4]`, `ForceSamples[1]`, `ForceSamples[2]`, `ForceSamples[3]`, `ForceSamples[4]`, `ForceInTStat`, `RptCounter`, `EncStatReg`, `Force` |

固件位 10（`0x400`）对应 PCSuite 从 1 开始编号的第 11 组。当控制器的 [`Identity[62]`](Identity.zh.md) 位 13（`0x2000`）置位时，每个选中的轴按上表返回九个值。选择此组前，请检查所连接控制器的能力位。

在此布局中，`Force` 表示与直接读取该关键字相同的力值。CAN 使用 IEEE 754 binary32 编码该值，以太网和 RS-232 使用 IEEE 754 binary64。上位机先解码，再执行上位机侧的用户单位换算（如适用）。

支持位 10 但未置位该 `Identity[62]` 位的固件返回八个值。末项为 `EncStatReg` 或 `Force`，取决于固件版本，而回复本身无法区分。对于此类控制器，请将位 10 保持为 0，并分别读取所需的状态关键字。

每个固件版本中，各组的属性列表是固定的。组内容可能在固件版本之间变化（[Identity](Identity.md) 特性标志字会通告其中一些变化），因此该块只应针对生成它的固件版本进行解析。

## 示例

```text
AAllStat[1]=1        ; axis 1 (index bit 0), basic group (value bit 0)
AAllStat[3]=0x21     ; axes 1 and 2 (index 0b11), basic + less-important groups (value bits 0 and 5)
```

（数组索引为轴掩码，所赋的值为组掩码；值在二进制回复中返回，而非作为可打印的关键字值。）

## 另请参阅

- [UnitStat](UnitStat.md) — 单元硬件/固件健康状态
- [CIStatus](../05-central-i/CIStatus.md) — 每轴的 Central-i 状态组（组 4）
- [StatReg](../../07-status-and-faults/StatReg.md) — 基本组中包含的每轴状态字
