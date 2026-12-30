---
keyword: UserTimeUnit
summary: 上位机软件显示某轴速度、加速度和加加速度时使用的时间单位。
can_code: 968
availability:
- controller
- ci-master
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
  - 0
  - 2
  default: 0
  scaling: 1.0
  implemented: final
overrides: {}
last_updated: '2026-12-29'
doc_revision: '2026.12'
language: zh-CN
---
# UserTimeUnit

如果固件的 About 数据中列出了 `UserTimeUnit`，就可以为每个轴单独保存时间单位。上位机软件按该单位显示和接受速度、加速度和加加速度。

| 值 | 时间单位 | 速度 | 加速度 | 加加速度 |
|---|---|---|---|---|
| 0 | 秒（默认） | 单位/s | 单位/s² | 单位/s³ |
| 1 | 毫秒 | 单位/ms | 单位/ms² | 单位/ms³ |
| 2 | 采样周期 | 单位/采样 | 单位/采样² | 单位/采样³ |

控制器只保存该选择。与控制器之间收发的所有数值仍以计数和秒为单位，运动不受影响。换算由上位机软件完成，因此只有在软件支持该功能，且该轴的 [UserUnitsEn](UserUnitsEn.md) 为 1 时，该选择才有效。

一个采样周期即一个控制周期：在 AGM800-EC、AGD155-EC、AGD156-EC 和 AGD101-EC 上为 1/16,000 s，在大多数其他产品上为 1/16,384 s。因此，在控制频率不同的产品上，相同的“单位/采样”数值对应不同的速度。

该设置按轴保存，执行 `ASave` 后断电不丢失。加载引入此关键字之前保存的参数时，时间单位为秒。

## 示例

```text
AUserTimeUnit=2     ; 上位机软件以“单位/采样”显示 A 轴
AUserTimeUnit=0     ; 恢复为秒（默认）
AUserTimeUnit       ; 读取当前设置
```

## 另请参阅

- [UserUnitsEn](UserUnitsEn.md) — 主使能
- [PosUnitFct](PosUnitFct.md) — 位置比例系数
