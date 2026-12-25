---
summary: Timing and units at 16,000 Hz
last_updated: '2026-12-18'
doc_revision: '2026.12'
---
# Timing and units at 16,000 Hz

AGM800-EC and the C28388 drives AGD155-EC, AGD156-EC and AGD101-EC run their control loop at **16,000 Hz**: **62.5 µs per cycle**. Their [Identity](../01-status/Identity.md) product types are 16, 12, 14 and 13. Most other products run at 16,384 Hz.

This page describes firmware that sets bit `0x400` of `Identity[62]` (word 2), the continuous-domain convention. With that bit set, the control rate changes the duration of keywords that count samples, a few filters that act per sample, and the limits listed below; every other keyword means the same as on a 16,384 Hz product. Released firmware sets the bit from v5.3.0-rc8 on, the first release with these units. Earlier firmware is covered at the end of this page.

## Physical units

- Velocity, acceleration and jerk keywords are in counts/s, counts/s² and counts/s³, or in user units where the keyword uses them. A value reads back as written. No conversion factor applies.
- [About](../01-status/About.md) and [ParamAbout](../01-status/ParamAbout.md) report each keyword's range and default in the keyword's own units.
- Gains, feedforwards and filters mean the same as on a 16,384 Hz product, except MasterFilt and HallOnlyFilt (see below). A tuning moved between products gives the same loop.
- [InjectedValue](../../13-injection/InjectedValue.md) reads in counts/s when [InjectPoint](../../13-injection/InjectPoint.md) selects the velocity command.

Embedded `UsrUnits`, `AuxUsrUnits` and `PDUsrUnits` ratios apply to position, velocity, acceleration and jerk keywords, as on every other product.

## Keywords counted in samples

These keywords count control cycles, so their duration follows the 16,000 Hz rate. One cycle is 62.5 µs; 1000 cycles are 62.5 ms.

- [CounterUp](CounterUp.md) and [CounterDown](CounterDown.md) change by one every cycle.
- [CANDelay](../04-communication/CANDelay.md) is in cycles.
- [EncAbsErrTime](../../03-encoder/07-absolute-encoder/EncAbsErrTime.md) is in cycles.
- [MasterFilt](../../10-motion/07-motion-mode-gear-motion/MasterFilt.md) and [HallOnlyFilt](../../15-commutation/HallOnlyFilt.md) are weights per cycle. The same value gives a 2.4% longer time constant than on a 16,384 Hz product.
- [RefOffsetSamp](../../10-motion/03-kinematics-configuration/RefOffsetSamp.md) is in cycles. [RefOffsetStep](../../10-motion/03-kinematics-configuration/RefOffsetStep.md) is a velocity in counts/s and is the same on every product.
- [Jerk](../../10-motion/03-kinematics-configuration/Jerk.md) smooths the reference over 2^n cycles.
- [BuffSlopes](../../10-motion/12-motion-mode-spline-buffer/BuffSlopes.md) is per 1000 cycles.
- [RecGap](../../19-data-recording/RecGap.md) is in cycles per recorded sample.
- Cycle counters and cycle-based logging timestamps return cycles.

## Limits that follow the control rate

| Keyword | 16,000 Hz products | 16,384 Hz products |
|---|---|---|
| [MapErrOnStep](../../04-error-mapping/MapErrOnStep.md) maximum | 16000 | 16384 |
| [RefOffsetStep](../../10-motion/03-kinematics-configuration/RefOffsetStep.md) range | ±160000 | ±163840 |
| [dPosRefFilt](../../11-control-tuning/04-velocity-control/dPosRefFilt.md) value above which the filter is bypassed | 800000 | 819200 |
| [FIFOPushParA](../../10-motion/11-motion-mode-fifo/FIFOPushParA.md) smallest acceleration | 16000 counts/s² | 16384 counts/s² |

## Millisecond keywords

Millisecond keywords count 16 cycles per ms, which is exactly 1 ms at 16,000 Hz. For example, 100 ms is 1600 cycles. They include:

`StuckTime`, `MaxVBusTime`, `InjectTimeOn`, `RptWait`, `DualStuckTime`, `ScheduleTime`, `InTargetTime`, `CurrCmdHTime`, `CurrCmdCntr`, `BrakeLockTime`, `BrakeRelTime`, `PDEndTime`, `UPMRptTime`, `ForceCmdHTime`, `ForceCmdCntr`, `ForceInTTime`, `WaitTime`, `PStatInterval`, `PushEvFlushMs`.

## Firmware without the continuous-domain flag

On 16,000 Hz firmware that does not set bit `0x400`:

- The keywords in the table below read and write in counts/s, counts/s² and counts/s³, but About and ParamAbout report their raw internal range and default. Divide those by the factor to get the keyword's units, allowing for integer rounding. For example, MapErrOnStep reports an internal maximum of 16384; its largest accepted command is 16000.
- `UsrUnits`, `AuxUsrUnits` and `PDUsrUnits` do not scale the keywords in the table. They are always in counts and seconds.
- Gains, feedforwards and filters act per 16,000 Hz cycle, so a tuning made on a 16,384 Hz product gives a loop that differs by up to about 7%.
- Some keywords outside the table act in internal units, 2.4% to 7.4% away from counts/s: for example GantryVel, GantryAuxVel, MaxAcc, VecJerkInAcc, VecJerkInDec and FIFOPosVelOf.

| Keyword | Factor |
|---|---|
| [Vel](../../10-motion/01-kinematics-status/Vel.md) | 1.024 |
| [AuxVel](../../10-motion/01-kinematics-status/AuxVel.md) | 1.024 |
| [PDVel](../../10-motion/06-motion-mode-pulse-and-direction-pd/PDVel.md) | 1.024 |
| [VelErr](../../10-motion/01-kinematics-status/VelErr.md) | 1.024 |
| [VelRef](../../10-motion/01-kinematics-status/VelRef.md) | 1.024 |
| [MaxVel](../../06-protections/03-motion/general-maximum-limits/MaxVel.md) | 1.024 |
| [MaxVelErr](../../06-protections/03-motion/general-maximum-limits/MaxVelErr.md) | 1.024 |
| [StuckVel](../../06-protections/03-motion/motor-stuck-protection/StuckVel.md) | 1.024 |
| [InjectVelAmp](../../13-injection/InjectVelAmp.md) | 1.024 |
| [Accel](../../10-motion/03-kinematics-configuration/Accel.md) | 1.048576 |
| [Decel](../../10-motion/03-kinematics-configuration/Decel.md) | 1.048576 |
| [Speed](../../10-motion/03-kinematics-configuration/Speed.md) | 1.024 |
| [EmrgDec](../../10-motion/03-kinematics-configuration/EmrgDec.md) | 1.048576 |
| [dPosRef](../../10-motion/01-kinematics-status/dPosRef.md) | 1.024 |
| [DualStuckVel](../../06-protections/03-motion/dual-loop-stuck-protection/DualStuckVel.md) | 1.024 |
| [ScheduleVel](../../11-control-tuning/01-general-keywords/ScheduleVel.md) | 1.024 |
| [InTargetVelTh](../../10-motion/05-motion-status/InTargetVelTh.md) | 1.024 |
| [SpeedChgNew](../../10-motion/03-kinematics-configuration/SpeedChgNew.md) | 1.024 |
| AutoGVelTh | 1.024 |
| AutoGAccTh | 1.048576 |
| [MaxVelErrOL](../../06-protections/03-motion/general-maximum-limits/MaxVelErrOL.md) | 1.024 |
| [CNCAVel](../../10-motion/09-motion-mode-cnc/CNCAVel-CNCBVel.md) | 1.024 |
| [MapErrOnStep](../../04-error-mapping/MapErrOnStep.md) | 1.024 |
| [JerkInAcc](../../10-motion/03-kinematics-configuration/JerkInAcc.md) | 1.073741824 |
| [JerkInDec](../../10-motion/03-kinematics-configuration/JerkInDec.md) | 1.073741824 |
| [RetractSpeed](../../08-axis-operation/02-position-operation-mode/RetractSpeed.md) | 1.024 |
| [VecSpeed](../../10-motion/10-motion-mode-vector/VecSpeed.md) | 1.024 |
| [VecAccel](../../10-motion/10-motion-mode-vector/VecAccel.md) | 1.048576 |
| [VecDecel](../../10-motion/10-motion-mode-vector/VecDecel.md) | 1.048576 |
| [VecEmrgDec](../../10-motion/10-motion-mode-vector/VecEmrgDec.md) | 1.048576 |
| [VecdPosRef](../../10-motion/10-motion-mode-vector/VecdPosRef.md) | 1.024 |
| [CNCBVel](../../10-motion/09-motion-mode-cnc/CNCAVel-CNCBVel.md) | 1.024 |
| [ddPosRef](../../10-motion/01-kinematics-status/ddPosRef.md) | 1.048576 |
| [dddPosRef](../../10-motion/01-kinematics-status/dddPosRef.md) | 1.073741824 |
| [FricVStribPos](../../../03-special-features/friction-compensation/FricVStribPos.md) | 1.024 |
| [FricVStribNeg](../../../03-special-features/friction-compensation/FricVStribNeg.md) | 1.024 |
| [FricVBandPos](../../../03-special-features/friction-compensation/FricVBandPos.md) | 1.024 |
| [FricVBandNeg](../../../03-special-features/friction-compensation/FricVBandNeg.md) | 1.024 |

`MapErrOnStep` is a dimensionless ramp step, not a velocity; its internal counter full scale remains 16384.
