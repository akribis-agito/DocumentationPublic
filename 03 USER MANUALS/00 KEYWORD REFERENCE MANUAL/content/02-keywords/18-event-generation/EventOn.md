---
keyword: EventOn
summary: Arms event generation; loads the first compare position and is mutually exclusive with Lock.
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
last_updated: '2026-11-29'
doc_revision: '2026.11'
---
# EventOn

Arms event generation; loads the first compare position and is mutually exclusive with Lock.

## Overview

`EventOn = 1` arms the position-compare engine: the controller loads the first compare position (according to [EventType](EventType.md)) and starts watching the feedback position so an output pulse is fired each time a configured compare position is crossed. It should be set while the axis is at a position before the first requested event (smaller than [EventBegPos](EventBegPos.md) when moving in the positive direction) to prevent unexpected behavior.

Arming is a `0 → 1` edge: writing `EventOn = 1` while it is already `1` does not restart the sequence. The finite by-gap validation below still runs on that write; if it fails, the command returns error 14 and preserves the current `EventOn` value. On firmware providing [EventLoad](EventLoad.md), `EventOn = 1` with `EventType = 3` is instead refused with error 151 unless the prepared table is Ready, including a repeated `EventOn = 1` during a run; the current `EventOn` value is preserved. Disarm before changing the window or gap. Outside prepared table mode, the `0 → 1` transition resets [EventCntr](EventCntr.md) to `0` (and, on standalone products, clears the position-capture enable since the two functions share the same pin).

## How it works

### Arming (0 → 1)

For a finite by-gap sequence (`EventType = 1`, `EventAlwaysOn = 0`), `EventGap` must be nonzero and advance from `EventBegPos` toward `EventEndPos`: positive for an increasing window, negative for a decreasing window. A zero gap or a gap pointing away from the end causes `EventOn = 1` to be refused with error **14**; a disarmed sequence stays disarmed and its configured positions and gap remain available for correction. For example, begin `20000` and end `200` require a negative gap such as `-100`; `+100` is refused. This check does not change single-event, table-event or endless-mode arming.

The following arm-time preparation applies to the other event types and older implementations. EventLoad-managed mode 3 uses its already-prepared table, as described below.

When `EventOn` transitions from `0` to `1` the controller:

1. Resets [EventCntr](EventCntr.md) to `0`.
2. Selects the first compare position from the scheme set by [EventType](EventType.md): [EventBegPos](EventBegPos.md) for single-event and by-gap modes, or the first table entry (start index) for table modes.
3. Determines the expected travel direction — for single-event mode from the current position relative to [EventBegPos](EventBegPos.md); for by-gap mode from [EventEndPos](EventEndPos.md) relative to [EventBegPos](EventBegPos.md) (so the window may run in either direction); in table mode the direction is derived per entry as the engine advances.
4. Configures the output-pulse shape from [EventPulseWid](EventPulseWid.md) and the routing from [EventSelect](EventSelect.md) / [EventTableSel](EventTableSel.md), loads the first compare position, and starts the compare unit.

The first compare position is reported in [EventNextPos](EventNextPos.md).

### Per-cycle compare → fire → advance

For the single-event, fixed-gap and software-table modes, each control cycle the engine compares the feedback position against [EventNextPos](EventNextPos.md). When the position reaches the compare point in the expected direction, the output pulse is fired, the event is counted, and the next compare position is prepared:

- **Single event** — generation stops; `EventOn` returns to `0`.
- **By gap** — the compare point advances by [EventGap](EventGap.md). Generation continues until the point passes [EventEndPos](EventEndPos.md), then stops and `EventOn` returns to `0` (unless continuous operation is forced by [EventAlwaysOn](EventAlwaysOn.md)).
- **By table** — the engine steps to the next table entry and reloads [EventSelect](EventSelect.md) from [EventTableSel](EventTableSel.md). After the last entry, generation stops and `EventOn` returns to `0`.

On an incremental (or SIN-COS) encoder the compare and the pulse are performed in hardware, so the pulse is placed precisely at the crossing; the controller only services the bookkeeping each cycle. On an absolute / other non-incremental encoder the compare is done in firmware against the feedback position once per control cycle, so timing is limited to the control-cycle granularity.

### Mutual exclusivity with Lock (standalone only)

On standalone products the position-compare output and the position-capture trigger ([LockEn](../03-encoder/03-event-based-feedback-logging/LockEn-AuxLockEn.md)) share the same hardware pin, so only one can be active at a time. Arming `EventOn = 1` automatically clears `LockEn`, and arming `LockEn` automatically clears `EventOn`. This restriction does not apply to Central-i products, where the two features use independent hardware in the remote drive.

### Central-i coordinate changes while armed

Except for the EventLoad-managed mode-3 run described below, `SetPosition` and `ZeroPosErr` preserve the physical targets of an already-armed hardware event sequence, including table targets sent afterward. Lock captures can use the new origin while that event sequence continues. A new `EventOn` transition from `0` to `1` establishes the next sequence in the current coordinate frame: mode 0 relearns the hardware offset, while mode 1 uses the initialized offset maintained across `SetPosition` and `ZeroPosErr`. Writing `1` while already enabled performs no realignment.

### AGM800 and AGM800-EC hardware-table preload

On AGM800 and AGM800-EC firmware implementing [EventLoad](EventLoad.md), `EventType=3` requires a complete prepared table before `EventOn=1`. Configure and upload the selected rows, run `EventCorrect` first if selecting corrected positions, issue `EventLoad`, then wait for [EventStatus](EventStatus.md) Ready (bit 1). Loading does not arm the output. A failed or incomplete load cannot arm.

`EventOn=0` stops/cancels and discards the prepared run. Reload the selected range for every run; there is no retained-window or reconnect-resume workflow. Relevant table, coordinate, source or pulse-setting changes invalidate a prepared load and are refused during an active run. Other event types retain their existing arming behavior.


### If arming returns error 151 on AGM800 or AGM800-EC

| When `EventOn=1` is refused | What to do |
|---|---|
| A previous event request is still awaiting a reply, or the controller is waiting for the remote to confirm that the previous sequence is disabled. | Wait for the exchange to finish, then try arming again. |
| The remote disable operation failed, or a CNC fixed-gap event command failed and the controller could no longer disable the sequence through that channel. | Reconnect the remote before arming again. |
| A hardware event table (`EventType=3`) is still loading, was cancelled, or its settings changed after loading. | Check [EventStatus](EventStatus.md). If loading is in progress, wait for Ready. For a cancelled or changed table, follow the [EventLoad](EventLoad.md) recovery procedure and wait for Ready before arming. |

## Examples

```text
AEventOn=1           ; arm event generation (set while below the first event position)
AEventOn=0           ; disable event generation
AEventOn            ; query the current state
```

## See also

- [EventType](EventType.md) — determines which position is loaded first
- [EventNextPos](EventNextPos.md) — reports the next compare position while armed
- [EventCntr](EventCntr.md) — when the pulse count resets and updates
- [EventAlwaysOn](EventAlwaysOn.md) — forces continuous (endless) by-gap generation
- [LockEn](../03-encoder/03-event-based-feedback-logging/LockEn-AuxLockEn.md) — position capture; shares the same pin on standalone products
