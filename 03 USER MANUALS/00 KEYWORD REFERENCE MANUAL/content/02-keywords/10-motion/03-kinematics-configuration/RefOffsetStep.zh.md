---
keyword: RefOffsetStep
summary: 在参考偏置修正期间叠加到位置参考的速度。
availability:
- controller
- ci-master
can_code: 166
attributes:
  access: rw
  scope: axis
  flash: false
  type: scalar
  array_size: 1
  data_type: int32
  ok_in_motion: true
  ok_motor_on: true
  units: user
  range:
  - -163840
  - 163840
  default: 0
  scaling: 1.0
  implemented: final
overrides:
  agd155-ec:
    range:
    - -160000
    - 160000
  agd155-ec-var34:
    range:
    - -160000
    - 160000
  agd155-ec-var34-3:
    range:
    - -160000
    - 160000
  agd156-ec:
    range:
    - -160000
    - 160000
  agd101-ec-34a:
    range:
    - -160000
    - 160000
  agd101-ec-17a:
    range:
    - -160000
    - 160000
  agm800-ec:
    range:
    - -160000
    - 160000
last_updated: '2026-12-04'
doc_revision: '2026.12'
language: zh-CN
---
# RefOffsetStep

在参考偏置修正期间叠加到位置参考的速度。

## 概述

`RefOffsetStep` 是在参考偏置修正期间叠加到位置参考的速度，单位为计数/s 或用户单位/s。它与 [RefOffsetSamp](RefOffsetSamp.md)（设置采样数）一起,控制将位置修正引入参考轨迹的速率。它是轴相关参数,不保存至闪存,可在任意时刻更改,包括运动期间。

## 工作原理

当一个修正已置位（[RefOffsetSamp](RefOffsetSamp.md) `> 0`）且轴处于运动中时,控制器在**每个**伺服周期将 `RefOffsetStep` 累加至高精度参考累加器。注入的总偏移为 `RefOffsetStep × RefOffsetSamp / 控制频率` 个计数。AGM800-EC、AGD155-EC、AGD156-EC 和 AGD101-EC 的控制频率为 16,000 Hz，大多数其他产品为 16,384 Hz。

该速度在所有产品上相同：`10000` 表示参考每秒偏移 10,000 个计数。适用嵌入式 `UsrUnits` 缩放。修正所需的时间取决于控制频率，因为 [RefOffsetSamp](RefOffsetSamp.md) 按采样计数。请使用较小的值：偏置绕过 [Accel](Accel.md)/[Decel](Decel.md) 规划器限制，较大的步长会在参考中产生剧烈的速度跳变。

正的 `RefOffsetStep` 使参考向前偏移,负值则向后。关于置位和自动清除行为,参见 [RefOffsetSamp](RefOffsetSamp.md)。

### 边界情况

- **电机失能 / 非运动中：** 该值被保持；不发生注入（倒计数也被保持）。
- **越界写入：** 超过每采样 10 个计数的值（16,384 Hz 产品为 ±163840，16,000 Hz 产品为 ±160000）,会以越界错误被拒绝,所存值保持不变（不会被钳位）。v4 和 v5 适用相同范围。
- **仿真模式（`MotorType` = 5）：** 不变。
- **ModRev 环绕：** 与 [RefOffsetSamp](RefOffsetSamp.md) 相同；偏置随环绕一并通过。
- **激活故障：** 该值被保留,但倒计数被清除。
- **大值：** 等于控制频率的值（`16384`，16,000 Hz 产品上为 `16000`）表示每采样一个计数。设置大于此的值需谨慎——它们在参考中转换为大的速度阶跃,可能使速度环饱和。
- **`RefOffsetStep = 0` 而 `RefOffsetSamp` 非零：** 倒计数仍会运行但不注入任何内容——空操作。
- **其他运动模式：** 在任何置位运动中位的模式下运行。

## 示例

```text
ARefOffsetStep=16384 ; add 16384 counts/s while armed (1 count per cycle at 16384 Hz)
ARefOffsetStep=-4096 ; 4096 counts/s backward
ARefOffsetStep      ; query current value
```

## 版本间变更

每采样 10 个计数的范围在 v4 和 v5 中均适用；注入机制不变。

## 另请参阅

- [RefOffsetSamp](RefOffsetSamp.md) — 施加偏置所经历的采样数
- [PosRef](../01-kinematics-status/PosRef.md) — 步长累加的目标参考累加器
