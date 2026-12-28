---
keyword: AllStat
summary: Ethernet-binary multi-axis status query used by the AAMotion API (being deprecated).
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
last_updated: '2026-12-26'
doc_revision: '2026.12'
---
# AllStat

Ethernet-binary multi-axis status query used by the AAMotion API (being deprecated).

`AllStat` is a function that returns a bulk block of axis statuses for several axes and several status categories in a single message.

## Overview

`AllStat` is a function that the AAMotion API calls to read multiple statuses across several axes in one round-trip. It works over both RS-232 ports, CAN and Ethernet. The **V1 Ethernet Binary** reply used by AAMotion contains 64-bit values in big-endian order, separated by commas and terminated by `>`. CAN still returns 32-bit values, and RS-232 uses its normal parameter-reply format.

> **Deprecation:** `AllStat` is scheduled to be deprecated / revamped. Avoid relying on it for new integrations.

## How it works

![AllStat selectors](allstat-selectors.svg)

`AllStat` takes two selectors:

- The **array index** is an *axis mask* — bit 0 selects axis 1, bit 1 selects axis 2, and so on. The function iterates over every axis whose bit is set.
- The **function value** is a *group mask* — each bit selects one status group (see the table). The function iterates over every group whose bit is set.

For each requested axis, and within it each requested group, the firmware walks a fixed list of properties for that group and appends each property's current value to the reply, in group order. Values are converted to the keyword's user units / scaling before being appended, exactly as a direct read of that keyword would return. Plain parameters (and parameters backed by a value-returning function) are supported; a property that is a pure function-type keyword is not supported and aborts the whole call with error **178**. Out-of-range array elements append `0`.

The number of values returned therefore depends on the requested axes and groups — the host must know the group layout below to parse the block.

### Status groups (function-value mask)

| Bit | Group | Contents (summary) |
|-----|-------|--------------------|
| 0 (0x001) | Basic | MotorOn, InjectType, Pos, Vel, PosErr, VelErr, MotionStat, ConFlt, MotionReason, StatReg, LimitsStat, HomingStat, DInPort |
| 1 (0x002) | Important extras | additional Vel elements, MotorCurr, ScheduleSet, MotionSamples, InTargetStat, ComtStatus |
| 2 (0x004) | User-program | ProgStat and ProgError for each program thread |
| 3 (0x008) | Complex motion | FIFOStatus and CNCAStatus elements |
| 4 (0x010) | Central-i | CIStatus elements (see [CIStatus](../05-central-i/CIStatus.md)) |
| 5 (0x020) | Less-important extras | Ia/Ib, Id/Iq, Va/Vb/Vc, AInPort, VBus, VLogic, PwrTemp, MotorTemp, Time |
| 6 (0x040) | References | PosRef, VelRef, CurrRef, dPosRef, CNCAPosRef, CNCAdPosRef |
| 7 (0x080) | Lock & events | LockEn, LockCntr, LockVal, EventOn, EventCntr, EventNextPos, EventSelect |
| 8 (0x100) | User parameters | UserParam[1]–[5] |
| 9 (0x200) | Added extras | DInPortHigh, BoardTemp |
| 10 (0x400, 1024) | Force and repeat status | `MotionSamples[4]`, `ForceSamples[1]`, `ForceSamples[2]`, `ForceSamples[3]`, `ForceSamples[4]`, `ForceInTStat`, `RptCounter`, `EncStatReg`, `Force` |

Firmware bit 10 (`0x400`) is Group 11 in PCSuite's one-based numbering. A controller with [`Identity[62]`](Identity.md) bit 13 (`0x2000`) set returns the nine values above for each selected axis. Check the capability on the connected controller before selecting this group.

In this layout, `Force` represents the same force value as a direct keyword read. CAN carries that cell as IEEE 754 binary32. Ethernet and RS-232 carry it as IEEE 754 binary64. The host decodes the cell before applying any host-side user-unit conversion.

Firmware that supports bit 10 but does not set this `Identity[62]` bit returns eight values. The last one is `EncStatReg` or `Force`, depending on the firmware build, and the reply does not show which. On such a controller, keep bit 10 clear and read the status keywords individually.

The exact property list of each group is fixed for a given firmware version. Group contents may change between firmware releases (the [Identity](Identity.md) feature-flag words advertise some of these changes), so the block should only be parsed against the firmware version that produced it.

## Examples

```text
AAllStat[1]=1        ; axis 1 (index bit 0), basic group (value bit 0)
AAllStat[3]=0x21     ; axes 1 and 2 (index 0b11), basic + less-important groups (value bits 0 and 5)
```

(The array index is the axis mask and the assigned value is the group mask; values are returned in the binary reply, not as a printable keyword value.)

## See also

- [UnitStat](UnitStat.md) — unit hardware/firmware health
- [CIStatus](../05-central-i/CIStatus.md) — the Central-i status group (group 4) per axis
- [StatReg](../../07-status-and-faults/StatReg.md) — the per-axis status word included in the basic group
