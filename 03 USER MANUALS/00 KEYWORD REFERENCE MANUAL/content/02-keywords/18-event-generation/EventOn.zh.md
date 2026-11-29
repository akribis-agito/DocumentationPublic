---
keyword: EventOn
summary: 使能事件生成；加载第一个比较位置，与 Lock 互斥。
availability:
- controller
- ci-master
can_code: 178
attributes:
  access: rw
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
  - 1
  default: 0
  scaling: 1.0
  implemented: final
overrides: {}
last_updated: '2026-11-01'
doc_revision: '2026.11'
language: zh-CN
---
# EventOn

使能事件生成；加载第一个比较位置，与 Lock 互斥。

## 概述

`EventOn = 1` 使能位置比较引擎：控制器加载第一个比较位置（根据 [EventType](EventType.md)），并开始监测反馈位置，每当跨越一个已配置的比较位置时触发输出脉冲。应在轴位于第一个请求事件之前的位置时设置（正向运动时小于 [EventBegPos](EventBegPos.md)），以防止意外行为。

使能为 `0 → 1` 边沿触发：在已为 `1` 时写入 `EventOn = 1` 不会重新启动序列。该写入仍会执行下述有限按间隔配置检查；检查失败时，命令返回错误 14，并保留当前 `EventOn` 值。在提供 [EventLoad](EventLoad.md) 的固件上，`EventType = 3` 时若已准备的表未处于 Ready 状态，`EventOn = 1` 将改为返回错误 151 而被拒绝（运行期间再次写入 `EventOn = 1` 亦然），并保留当前 `EventOn` 值。更改窗口或间隔前，请先禁用事件生成。`0 → 1` 跳变会将 [EventCntr](EventCntr.md) 复位为 `0`（在独立产品上，还会清除位置捕获使能，因为两者共用同一引脚）。

## 工作原理

### 使能（0 → 1）

对于有限的按间隔事件序列（`EventType = 1`、`EventAlwaysOn = 0`），`EventGap` 必须非零，且应从 `EventBegPos` 向 `EventEndPos` 推进：正向窗口使用正间隔，负向窗口使用负间隔。间隔为零或方向背离终点时，`EventOn = 1` 将被拒绝并返回错误 **14**；尚未使能的序列保持未使能，已配置的位置和间隔保留，便于修正。例如，起点为 `20000`、终点为 `200` 时，应使用 `-100` 等负间隔；`+100` 将被拒绝。此检查不改变单次事件、表格事件或无限模式的使能方式。

以下使能时的准备步骤适用于其他事件类型及旧实现。由 EventLoad 管理的模式 3 使用已经准备好的事件表，见下文。

当 `EventOn` 从 `0` 跳变至 `1` 时，控制器执行以下操作：

1. 将 [EventCntr](EventCntr.md) 复位为 `0`。
2. 根据 [EventType](EventType.md) 设置的方案选择第一个比较位置：单次事件和按间隔模式选择 [EventBegPos](EventBegPos.md)，表模式选择第一个表项（起始索引）。
3. 确定预期运动方向——单次事件模式根据当前位置相对于 [EventBegPos](EventBegPos.md) 确定；按间隔模式根据 [EventEndPos](EventEndPos.md) 相对于 [EventBegPos](EventBegPos.md) 确定（因此窗口可双向运行）；表模式在引擎推进时逐项确定方向。
4. 根据 [EventPulseWid](EventPulseWid.md) 配置输出脉冲形状，根据 [EventSelect](EventSelect.md) / [EventTableSel](EventTableSel.md) 配置路由，加载第一个比较位置，并启动比较单元。

第一个比较位置在 [EventNextPos](EventNextPos.md) 中报告。

### 每周期比较 → 触发 → 推进

使能后，引擎在每个控制周期将反馈位置与 [EventNextPos](EventNextPos.md) 进行比较。当位置在预期方向上到达比较点时，触发输出脉冲，[EventCntr](EventCntr.md) 递增，并准备下一个比较位置：

- **单次事件** — 生成停止；`EventOn` 返回 `0`。
- **按间隔** — 比较点按 [EventGap](EventGap.md) 推进。生成持续直至比较点越过 [EventEndPos](EventEndPos.md)，然后停止，`EventOn` 返回 `0`（除非由 [EventAlwaysOn](EventAlwaysOn.md) 强制连续运行）。
- **按表** — 引擎步进至下一个表项，并从 [EventTableSel](EventTableSel.md) 重新加载 [EventSelect](EventSelect.md)。最后一项完成后，生成停止，`EventOn` 返回 `0`。

对于增量式（或 SIN-COS）编码器，比较和脉冲由硬件完成，因此脉冲精确地放置在跨越点；控制器仅在每个周期处理记录工作。对于绝对式或其他非增量式编码器，比较在固件中每个控制周期针对反馈位置执行一次，因此时序受限于控制周期精度。

### 与 Lock 的互斥关系（仅限独立产品）

在独立产品上，位置比较输出和位置捕获触发（[LockEn](../03-encoder/03-event-based-feedback-logging/LockEn-AuxLockEn.md)）共用同一硬件引脚，因此两者不能同时激活。使能 `EventOn = 1` 会自动清除 `LockEn`，使能 `LockEn` 也会自动清除 `EventOn`。此限制不适用于 Central-i 产品，在 Central-i 产品上两项功能使用远程驱动器中独立的硬件。

### Central-i 使能期间的坐标变更

下述由 EventLoad 管理的模式 3 运行除外，`SetPosition` 和 `ZeroPosErr` 保持已经使能的硬件事件序列的物理目标位置，包括之后下发的表项。该事件序列继续运行时，锁存捕获可以使用新原点。下一次 `EventOn` 从 `0` 跳变至 `1` 时，新序列使用当前坐标系：模式 0 重新测定硬件偏移，模式 1 使用已初始化并随 `SetPosition` 和 `ZeroPosErr` 更新的偏移。在已经使能时再次写入 `1` 不会重新对齐。

### AGM800 与 AGM800-EC 硬件表预加载

在实现 [EventLoad](EventLoad.md) 的 AGM800 与 AGM800-EC 固件中，`EventType=3` 必须先完整准备所选事件表，才能执行 `EventOn=1`。配置并写入所选行；若使用校正位置，先运行 `EventCorrect`，再执行 `EventLoad`，并等待 [EventStatus](EventStatus.md) 的 Ready（位 1）。加载不会使能输出，失败或不完整的加载不能使能。

`EventOn=0` 停止或取消并丢弃本次准备的数据。每次运行都重新加载所选范围，不保留窗口，也不在重新连接后恢复。相关表格、坐标、源或脉冲设置的修改会使已准备的数据失效，运行期间不允许修改。其他事件类型保持原有使能行为。


### AGM800 或 AGM800-EC 使能事件时返回错误 151

| `EventOn=1` 被拒绝时的情况 | 处理方法 |
|---|---|
| 上一次事件请求仍在等待应答，或控制器正在等待远端确认已禁用上一事件序列。 | 等待此次通信完成，再尝试使能。 |
| 禁用远端事件的操作失败，或 CNC 固定间隔事件命令失败，导致控制器无法再通过该通道禁用事件序列。 | 重新连接远端后，再使能事件。 |
| 硬件事件表（`EventType=3`）仍在加载、加载已取消，或加载后设置已变更。 | 检查 [EventStatus](EventStatus.zh.md)。若仍在加载，等待 Ready。若已取消或设置已变更，按 [EventLoad](EventLoad.zh.md) 的恢复步骤重新加载，待 Ready 后再使能。 |

## 示例

```text
AEventOn=1           ; 使能事件生成（在第一个事件位置之前设置）
AEventOn=0           ; 禁用事件生成
AEventOn            ; 查询当前状态
```

## 另请参阅

- [EventType](EventType.md) — 决定首先加载的位置
- [EventNextPos](EventNextPos.md) — 使能时报告下一个比较位置
- [EventCntr](EventCntr.md) — 在 0 → 1 使能边沿时复位为 0
- [EventAlwaysOn](EventAlwaysOn.md) — 强制连续（无限）按间隔生成
- [LockEn](../03-encoder/03-event-based-feedback-logging/LockEn-AuxLockEn.md) — 位置捕获；在独立产品上共用同一引脚
