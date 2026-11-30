---
keyword: EventTableWid
summary: Sets the pulse width for each event table entry. A value of -1 uses the inherited or global width according to the table mode and first entry.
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
---
# EventTableWid

Sets the pulse width for each event table entry. A value of -1 uses the inherited or global width according to the table mode and first entry.

## Overview

`EventTableWid` is an array that specifies the pulse width for each [EventTable](EventTable.md) entry individually, overriding the global [EventPulseWid](EventPulseWid.md) for selected entries. The width units follow [EventPulseRes](EventPulseRes.md) (microseconds or nanoseconds), the same as `EventPulseWid`. It is an axis-related array parameter and is not saved to flash.

On implementations without `EventTblMode`, the per-entry widths are applied only in the software event-by-table scheme ([EventType](EventType.md) = `2`). In the hardware-buffered table scheme ([EventType](EventType.md) = `3`), and in all non-table schemes, `EventTableWid` is ignored and the global [EventPulseWid](EventPulseWid.md) is used.

For AGM800 and AGM800-EC original-engine preloads (`EventType=3` with [EventLoad](EventLoad.md)), [EventTblMode](EventTblMode.md)=0 resolves the first selected row's width once for all rows. Mode 1 resolves selected rows in order using the hardware carry-forward rule described here. Settings are committed with their positions before arming. Changing widths invalidates a prepared load and is refused during a run.

The effective width must fit the existing 13-bit hardware field (1–8191 units; an effective width of 0 is accepted only on the first selected row, where it selects toggle mode) after the existing fine/coarse conversion. If it still does not fit, preparation fails before arm; it is not silently truncated. This restriction does not change EventType=2. In both hardware preload modes the first resolved width sets polarity for the entire run. For example, in mode 1, a first row of -1 with a negative EventPulseWid selects inverted polarity even for later positive widths. Those rows may change pulse duration and output selection. In pulse mode, a width that rounds to zero hardware steps fails preparation.

For this hardware preload path, a first selected width of -1 is resolved through `EventPulseWid`; an effective zero selects run-wide toggle in both modes. After a nonzero first effective width, mode 1 resolves each row and carries the most recent non--1 width forward. A later row whose width is zero fails preparation and sets the [EventStatus](EventStatus.md) Fault bit; it never produces a zero-width pulse. A later -1 takes the most recent non--1 width, or `EventPulseWid` when no earlier row set one.

## How it works

The following software-table reference and examples do not override the hardware preload rules above.

The width behavior is decided first by the value at the begin entry — the entry at the [EventTableBeg](EventTableBeg.md) index — which sets the mode for the whole event session:

| Begin-entry value | Behavior for the whole active range |
|-------------------|-------------------------------------|
| 0 | **Toggle mode** for the entire session: each event changes the output state instead of producing a fixed-duration pulse. Per-entry widths are not applied. |
| -1 (default) | The global [EventPulseWid](EventPulseWid.md) is used for **every** event; per-entry widths are ignored. |
| Positive | **Per-entry widths** are used, with carry-forward (see below). |

When the begin entry is positive, each entry's width is resolved as follows:

| Entry value | Width used for that entry |
|-------------|---------------------------|
| Positive | The requested pulse duration in [EventPulseRes](EventPulseRes.md) units. It becomes the carried-forward width for later `-1` entries. |
| -1 | The carried-forward width — the most recent non-`-1` per-entry value seen earlier in the active range; if none has been seen yet, the global [EventPulseWid](EventPulseWid.md). (A `0` entry also updates the carried width to `0`, so a later `-1` then sends zero rather than reaching back to an earlier positive value.) |
| 0 | The drive sends a width field of zero. Use a positive width when an output pulse is required. A `0` on a non-begin entry does **not** toggle — toggle mode is enabled only when the begin entry itself is `0`. |

On AGM800 and AGM800-EC firmware containing the software-table width fix, `EventType=2` with incremental or hardware SIN-COS feedback limits explicit and inherited pulse widths to **41.93792 ms** on every row. For 5.3.0-rc7 behavior, see [EventPulseWid](EventPulseWid.md).

The valid range for each entry is -1 to 10000000; -1 is the only negative value (it defers to the global width). Output polarity is taken from the sign of the width actually in use for the entry: a per-entry width is always non-negative, so inversion happens only when an entry defers (via `-1`) to a negative global [EventPulseWid](EventPulseWid.md). A positive per-entry width never inverts, even if the global is negative.

Set the begin entry ([EventTableBeg](EventTableBeg.md) index) to `-1` if you want the whole table to follow the global width by default, or to `0` to put the whole session in toggle mode.

## Examples

```text
; Per-entry widths (begin entry positive): set the begin entry to a width
AEventTableWid[1]=50     ; begin entry: 50-unit pulse; enables per-entry mode
AEventTableWid[2]=100    ; second entry uses a 100-unit pulse
AEventTableWid[3]=0      ; third entry sends a width of zero in pulse mode
AEventTableWid[2]        ; query the second entry's pulse width

; Global width for the whole range: set the begin entry to -1
AEventTableWid[1]=-1     ; whole active range uses the global EventPulseWid;
                         ; per-entry values on other entries are ignored

; Toggle mode for the whole session: set the begin entry to 0
AEventTableWid[1]=0      ; every event toggles the output instead of pulsing
```

## See also

- [EventPulseWid](EventPulseWid.md) — global pulse width used when an entry is -1
- [EventTableSel](EventTableSel.md) — per-entry selection
- [EventTable](EventTable.md) — table of event positions
