---
keyword: EventCntr
summary: Reports the event pulse count for the axis.
availability:
- controller
- ci-master
can_code: 186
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
  - -2147483648
  - 2147483647
  default: 0
  scaling: 1.0
  implemented: final
overrides: {}
last_updated: '2026-11-29'
doc_revision: '2026.11'
---
# EventCntr

Reports the event pulse count for the axis.

## When to read the count

On a Central-i incremental-encoder axis in fixed-gap mode ([EventType](EventType.md) = 1), the controller refreshes the count after an event indication. The reading can lag behind the pulses.

In hardware-buffered table mode (EventType = 3) using [EventLoad](EventLoad.md), preparing the table resets the count to zero. Repeated reads of `EventCntr` during the run still return zero, even after pulses have fired. When the remote signals the end of the table, the controller reads the final count and checks it against the number of selected entries. Wait for [EventStatus](EventStatus.md) to show Complete (bit 3) with Fault (bit 4) clear, then read the final count.

Other modes normally reset the count when [EventOn](EventOn.md) changes from 0 to 1. You can also write 0 to reset it. The drive rejects counter writes while it owns a prepared table job.

```text
AEventCntr
```
