---
summary: 16,000 Hz 下的时间与单位
last_updated: '2026-12-04'
doc_revision: '2026.12'
---
# 16,000 Hz 下的时间与单位

AGM800-EC 以及 C28388 驱动器 AGD155-EC、AGD156-EC 和 AGD101-EC 的控制环以 **16,000 Hz** 运行，每周期 **62.5 µs**。它们的 [Identity](../01-status/Identity.zh.md) 产品类型分别为 16、12、14 和 13。大多数其他产品以 16,384 Hz 运行。

本页描述置位 `Identity[62]`（字 2）的 `0x400` 位（连续域约定）的固件。置位该位时，控制频率影响按采样计数的关键字的时长、少数按每采样作用的滤波器以及下文所列的限值；其他关键字的含义与 16,384 Hz 产品相同。正式发布的固件自 v5.3.0-rc8 起置位该位，这也是首个采用这些单位的版本。此前的固件在本页末尾说明。

## 物理单位

- 速度、加速度和急动度关键字的单位为计数/s、计数/s² 和计数/s³；使用用户单位的关键字则为用户单位。写入的值按原值读回，不适用任何换算系数。
- [About](../01-status/About.zh.md) 和 [ParamAbout](../01-status/ParamAbout.zh.md) 以关键字自身的单位报告其范围和默认值。
- 增益、前馈和滤波器的含义与 16,384 Hz 产品相同，MasterFilt 和 HallOnlyFilt 除外（见下文）。在产品之间迁移的整定参数得到相同的控制环。
- 当 [InjectPoint](../../13-injection/InjectPoint.zh.md) 选择速度指令时，[InjectedValue](../../13-injection/InjectedValue.zh.md) 以计数/s 读出。

嵌入式 `UsrUnits`、`AuxUsrUnits` 和 `PDUsrUnits` 比例适用于位置、速度、加速度和急动度关键字，与所有其他产品相同。

## 按采样计数的关键字

以下关键字按控制周期计数，因此其时长随 16,000 Hz 频率而定。一个周期为 62.5 µs；1000 个周期为 62.5 ms。

- [CounterUp](CounterUp.zh.md) 和 [CounterDown](CounterDown.zh.md) 每个周期变化一次。
- [CANDelay](../04-communication/CANDelay.zh.md) 以周期为单位。
- [EncAbsErrTime](../../03-encoder/07-absolute-encoder/EncAbsErrTime.zh.md) 以周期为单位。
- [MasterFilt](../../10-motion/07-motion-mode-gear-motion/MasterFilt.zh.md) 和 [HallOnlyFilt](../../15-commutation/HallOnlyFilt.zh.md) 是每周期的权重。相同的值得到的时间常数比 16,384 Hz 产品长 2.4%。
- [RefOffsetSamp](../../10-motion/03-kinematics-configuration/RefOffsetSamp.zh.md) 以周期为单位。[RefOffsetStep](../../10-motion/03-kinematics-configuration/RefOffsetStep.zh.md) 是以计数/s 表示的速度，在所有产品上相同。
- [Jerk](../../10-motion/03-kinematics-configuration/Jerk.zh.md) 在 2^n 个周期上平滑参考。
- [BuffSlopes](../../10-motion/12-motion-mode-spline-buffer/BuffSlopes.zh.md) 以每 1000 个周期为单位。
- [RecGap](../../19-data-recording/RecGap.zh.md) 以每个记录采样的周期数为单位。
- 周期计数器和基于周期的记录时间戳返回周期数。

## 随控制频率变化的限值

| 关键字 | 16,000 Hz 产品 | 16,384 Hz 产品 |
|---|---|---|
| [MapErrOnStep](../../04-error-mapping/MapErrOnStep.zh.md) 最大值 | 16000 | 16384 |
| [RefOffsetStep](../../10-motion/03-kinematics-configuration/RefOffsetStep.zh.md) 范围 | ±160000 | ±163840 |
| [dPosRefFilt](../../11-control-tuning/04-velocity-control/dPosRefFilt.zh.md) 高于此值时滤波器被旁路 | 800000 | 819200 |
| [FIFOPushParA](../../10-motion/11-motion-mode-fifo/FIFOPushParA.zh.md) 最小加速度 | 16000 计数/s² | 16384 计数/s² |

## 毫秒关键字

毫秒关键字按每 ms 16 个周期计数，在 16,000 Hz 下恰为 1 ms。例如，100 ms 为 1600 个周期。包括：

`StuckTime`, `MaxVBusTime`, `InjectTimeOn`, `RptWait`, `DualStuckTime`, `ScheduleTime`, `InTargetTime`, `CurrCmdHTime`, `CurrCmdCntr`, `BrakeLockTime`, `BrakeRelTime`, `PDEndTime`, `UPMRptTime`, `ForceCmdHTime`, `ForceCmdCntr`, `ForceInTTime`, `WaitTime`, `PStatInterval`, `PushEvFlushMs`.

## 未置位连续域标志的固件

在未置位 `0x400` 位的 16,000 Hz 固件上：

- 下表中的关键字以计数/s、计数/s² 和计数/s³ 读写，但 About 和 ParamAbout 报告其内部原始范围和默认值。将这些值除以系数，并考虑整数舍入，即得到关键字的单位。例如，MapErrOnStep 报告的内部最大值为 16384；其可接受的最大指令为 16000。
- `UsrUnits`、`AuxUsrUnits` 和 `PDUsrUnits` 不缩放下表中的关键字，它们始终以计数和秒为单位。
- 增益、前馈和滤波器按每个 16,000 Hz 周期作用，因此在 16,384 Hz 产品上得到的整定参数所形成的控制环最多相差约 7%。
- 表外的部分关键字以内部单位作用，与计数/s 相差 2.4% 至 7.4%：例如 GantryVel、GantryAuxVel、MaxAcc、VecJerkInAcc、VecJerkInDec 和 FIFOPosVelOf。

| 关键字 | 系数 |
|---|---|
| [Vel](../../10-motion/01-kinematics-status/Vel.zh.md) | 1.024 |
| [AuxVel](../../10-motion/01-kinematics-status/AuxVel.zh.md) | 1.024 |
| [PDVel](../../10-motion/06-motion-mode-pulse-and-direction-pd/PDVel.zh.md) | 1.024 |
| [VelErr](../../10-motion/01-kinematics-status/VelErr.zh.md) | 1.024 |
| [VelRef](../../10-motion/01-kinematics-status/VelRef.zh.md) | 1.024 |
| [MaxVel](../../06-protections/03-motion/general-maximum-limits/MaxVel.zh.md) | 1.024 |
| [MaxVelErr](../../06-protections/03-motion/general-maximum-limits/MaxVelErr.zh.md) | 1.024 |
| [StuckVel](../../06-protections/03-motion/motor-stuck-protection/StuckVel.zh.md) | 1.024 |
| [InjectVelAmp](../../13-injection/InjectVelAmp.zh.md) | 1.024 |
| [Accel](../../10-motion/03-kinematics-configuration/Accel.zh.md) | 1.048576 |
| [Decel](../../10-motion/03-kinematics-configuration/Decel.zh.md) | 1.048576 |
| [Speed](../../10-motion/03-kinematics-configuration/Speed.zh.md) | 1.024 |
| [EmrgDec](../../10-motion/03-kinematics-configuration/EmrgDec.zh.md) | 1.048576 |
| [dPosRef](../../10-motion/01-kinematics-status/dPosRef.zh.md) | 1.024 |
| [DualStuckVel](../../06-protections/03-motion/dual-loop-stuck-protection/DualStuckVel.zh.md) | 1.024 |
| [ScheduleVel](../../11-control-tuning/01-general-keywords/ScheduleVel.zh.md) | 1.024 |
| [InTargetVelTh](../../10-motion/05-motion-status/InTargetVelTh.zh.md) | 1.024 |
| [SpeedChgNew](../../10-motion/03-kinematics-configuration/SpeedChgNew.zh.md) | 1.024 |
| AutoGVelTh | 1.024 |
| AutoGAccTh | 1.048576 |
| [MaxVelErrOL](../../06-protections/03-motion/general-maximum-limits/MaxVelErrOL.zh.md) | 1.024 |
| [CNCAVel](../../10-motion/09-motion-mode-cnc/CNCAVel-CNCBVel.zh.md) | 1.024 |
| [MapErrOnStep](../../04-error-mapping/MapErrOnStep.zh.md) | 1.024 |
| [JerkInAcc](../../10-motion/03-kinematics-configuration/JerkInAcc.zh.md) | 1.073741824 |
| [JerkInDec](../../10-motion/03-kinematics-configuration/JerkInDec.zh.md) | 1.073741824 |
| [RetractSpeed](../../08-axis-operation/02-position-operation-mode/RetractSpeed.zh.md) | 1.024 |
| [VecSpeed](../../10-motion/10-motion-mode-vector/VecSpeed.zh.md) | 1.024 |
| [VecAccel](../../10-motion/10-motion-mode-vector/VecAccel.zh.md) | 1.048576 |
| [VecDecel](../../10-motion/10-motion-mode-vector/VecDecel.zh.md) | 1.048576 |
| [VecEmrgDec](../../10-motion/10-motion-mode-vector/VecEmrgDec.zh.md) | 1.048576 |
| [VecdPosRef](../../10-motion/10-motion-mode-vector/VecdPosRef.zh.md) | 1.024 |
| [CNCBVel](../../10-motion/09-motion-mode-cnc/CNCAVel-CNCBVel.zh.md) | 1.024 |
| [ddPosRef](../../10-motion/01-kinematics-status/ddPosRef.zh.md) | 1.048576 |
| [dddPosRef](../../10-motion/01-kinematics-status/dddPosRef.zh.md) | 1.073741824 |
| [FricVStribPos](../../../03-special-features/friction-compensation/FricVStribPos.zh.md) | 1.024 |
| [FricVStribNeg](../../../03-special-features/friction-compensation/FricVStribNeg.zh.md) | 1.024 |
| [FricVBandPos](../../../03-special-features/friction-compensation/FricVBandPos.zh.md) | 1.024 |
| [FricVBandNeg](../../../03-special-features/friction-compensation/FricVBandNeg.zh.md) | 1.024 |

`MapErrOnStep` 是无量纲斜坡步长，不是速度；其内部计数器满量程仍为 16384。
