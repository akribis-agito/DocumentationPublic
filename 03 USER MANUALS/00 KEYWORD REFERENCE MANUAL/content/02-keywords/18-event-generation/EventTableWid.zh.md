---
keyword: EventTableWid
summary: 逐条设置事件脉宽。设为 -1 时，使用继承的脉宽或全局 EventPulseWid，具体取决于表模式和起始条目。
availability:
- controller
- ci-master
can_code: 497
attributes:
  access: rw
  scope: axis
  flash: false
  type: array
  array_size: 101
  data_type: int32
  ok_in_motion: true
  ok_motor_on: true
  units: none
  range:
  - -1
  - 10000000
  default: -1
  scaling: 1.0
  implemented: final
overrides:
  ci-master:
    array_size: 65001
last_updated: '2026-11-30'
doc_revision: '2026.11'
language: zh-CN
---
# EventTableWid

逐条设置事件脉宽。设为 -1 时，使用继承的脉宽或全局 EventPulseWid，具体取决于表模式和起始条目。

## 概述

`EventTableWid` 是一个数组，为每个 [EventTable](EventTable.md) 条目单独指定脉冲宽度，覆盖选定条目的全局 [EventPulseWid](EventPulseWid.md)。宽度单位与 `EventPulseWid` 相同，遵循 [EventPulseRes](EventPulseRes.md)（微秒或纳秒）。这是一个轴相关的数组参数，不保存至闪存。

在未提供 `EventTblMode` 的实现中，按条目宽度仅在软件事件按表方案（[EventType](EventType.md) = `2`）中应用。在硬件缓冲表方案（[EventType](EventType.md) = `3`）以及所有非表方案中，`EventTableWid` 被忽略，使用全局 [EventPulseWid](EventPulseWid.md)。

对于 AGM800 与 AGM800-EC 原有引擎预加载（支持 [EventLoad](EventLoad.md) 的 `EventType=3`），[EventTblMode](EventTblMode.md)=0 仅解析首个所选行的宽度，并用于所有行。模式 1 按顺序使用此处说明的硬件向后继承规则解析各所选行。使能前，设置与其位置一同提交。修改宽度会使已准备的数据失效，运行期间不允许修改。

有效宽度在按原有规则选择细或粗分辨率后，必须能够装入现有 13 位硬件字段（1–8191 个单位；有效宽度为 0 仅在首个所选行上被接受，此时选择翻转模式）；若仍无法表示，准备过程会在使能前失败，不会静默截断。此限制不改变 EventType=2。 在硬件预加载的两种模式中，首个解析后的脉宽决定整次运行的极性。例如，在模式 1 中，如果首行为 -1 且 EventPulseWid 为负，后续行即使指定正脉宽，输出仍保持反向；后续行可改变脉宽大小和输出选择。在脉冲模式中，舍入为零个硬件步长的脉宽会使准备失败。

对于此硬件预加载路径，首个所选宽度为 -1 时使用 `EventPulseWid` 解析；有效值为零时，两种模式均在整个运行中采用翻转模式。首个有效宽度非零时，模式 1 逐行解析，并向后继承最近的非 -1 宽度。后续行宽度为零时，准备失败并置位 [EventStatus](EventStatus.md) 的 Fault 位，不会产生零宽度脉冲。后续 -1 取最近的非 -1 宽度；若之前没有行设置宽度，则使用 `EventPulseWid`。

## 工作原理

以下软件表参考说明及示例不覆盖上文的硬件预加载规则。

宽度行为首先由起始条目（位于 [EventTableBeg](EventTableBeg.md) 索引处）的值决定，该值为整个事件会话设定模式：

| 起始条目值 | 整个活动范围的行为 |
|-------------------|-------------------------------------|
| 0 | 整个会话采用**翻转模式**：每次事件改变输出状态，而不产生固定时长的脉冲。按条目宽度不应用。 |
| -1（默认） | 对**每个**事件使用全局 [EventPulseWid](EventPulseWid.md)；按条目宽度被忽略。 |
| 正值 | 使用**按条目宽度**，并向后传递（见下文）。 |

当起始条目为正值时，每个条目的宽度按如下规则解析：

| 条目值 | 该条目使用的宽度 |
|-------------|---------------------------|
| 正值 | 请求的脉冲时长，单位由 [EventPulseRes](EventPulseRes.md) 指定。该值也会传递给后续的 `-1` 条目。 |
| -1 | 向后传递宽度——即活动范围中更早出现的最近非 `-1` 按条目值；若尚未出现，则使用全局 [EventPulseWid](EventPulseWid.md)。（`0` 条目也会将传递宽度更新为 `0`，因此后续 `-1` 条目发送的脉宽字段仍为零，而非回溯到更早的正值。） |
| 0 | 驱动器发送的脉宽字段为零。需要输出脉冲时，请指定正脉宽。非起始条目的 `0` **不会**触发切换——翻转模式仅在起始条目本身为 `0` 时启用。 |

在包含软件表脉宽修复的 AGM800 和 AGM800-EC 固件中，对于使用增量式或硬件 SIN-COS 反馈的 `EventType=2`，各行显式设置和继承的脉宽上限均为 **41.93792 ms**。5.3.0-rc7 的行为见 [EventPulseWid](EventPulseWid.md)。

每个条目的有效范围为 -1 至 10000000；-1 是唯一的负值（延用全局宽度）。输出极性取自该条目实际使用宽度的符号：按条目宽度始终为非负值，因此仅当条目通过 `-1` 延用负值全局 [EventPulseWid](EventPulseWid.md) 时才发生反相。正值的按条目宽度不会反相，即使全局值为负。

若希望整个表默认使用全局宽度，将起始条目（[EventTableBeg](EventTableBeg.md) 索引处）设为 `-1`；若希望整个会话处于翻转模式，则设为 `0`。

## 示例

```text
; 按条目宽度（起始条目为正值）：将起始条目设为一个宽度值
AEventTableWid[1]=50     ; 起始条目：50 单位脉冲；启用按条目模式
AEventTableWid[2]=100    ; 第二个条目使用 100 单位脉冲
AEventTableWid[3]=0      ; 第三个条目在脉冲模式下发送零脉宽字段
AEventTableWid[2]        ; 查询第二个条目的脉冲宽度

; 整个范围使用全局宽度：将起始条目设为 -1
AEventTableWid[1]=-1     ; 整个活动范围使用全局 EventPulseWid；
                         ; 其他条目的按条目值被忽略

; 整个会话使用翻转模式：将起始条目设为 0
AEventTableWid[1]=0      ; 每次事件切换输出状态，而不产生脉冲
```

## 另请参阅

- [EventPulseWid](EventPulseWid.md) — 条目为 -1 时使用的全局脉冲宽度
- [EventTableSel](EventTableSel.md) — 按条目选择
- [EventTable](EventTable.md) — 事件位置表
