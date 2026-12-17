---
keyword: DrawMsgData
summary: The request in this scheme's controller mailbox, [1] the keyword's complex CAN code, [2] the value or argument, [3] the message type.
can_code: 985
availability:
- ci-master
attributes:
  access: ro
  scope: axis
  flash: false
  type: array
  array_size: 4
  data_type: float64
  ok_in_motion: true
  ok_motor_on: true
  units: none
  range: null
  default: 0.0
  scaling: 1.0
  implemented: final
overrides: {}
last_updated: '2026-12-17'
doc_revision: '2026.12'
---
# DrawMsgData

The request in this scheme's controller mailbox: [1] the keyword's complex CAN code, [2] the value or argument, [3] the message type.

## Overview

`DrawMsgData` holds the request that a Draw Control scheme's **MessageToController** block left for the controller. A request waits while [DrawMsg](DrawMsg.md) is not 0; after it runs, `DrawMsgData` keeps it until the scheme places its next one. The axis prefix selects the scheme: `ADrawMsgData` belongs to the scheme on axis A, whatever axis its request addresses.

`DrawMsgData` is read-only over the communication link: only the scheme's blocks write it. A write returns error `23`.

## How it works

| Index | Contents |
|---|---|
| 1 | The complex CAN code of the keyword to run: its CAN code + 1024 × its axis (A = 0) + 65536 × its array index |
| 2 | The value to assign, or the argument of a command that takes one, as it would be typed in the terminal |
| 3 | The message type: 1 for an assignment and for a command with an argument (`AProgRun[1],1`), 2 for a command without one (`AStop`) |

The controller refuses a request it cannot read, writes the error code to [ErrLog](../07-status-and-faults/ErrLog.md) and adds 1 to [DrawMsgErrCnt](DrawMsgErrCnt.md): error `13` when [1] is not a whole number, `2` when it names an axis the controller does not have, `3` when [3] is neither 1 nor 2. A request it can read runs as the same line typed in the terminal runs, and is refused or fails with the same error.

Loading a drawing, at power-on or after a download or an erase, sets every index of every scheme to 0. `DrawMsgData` is not saved to flash.

## Examples

`BSpeed=12345` from the scheme on axis B:

```text
BDrawMsgData[1]      ; 1162: Speed (138) + 1024 × axis B (1)
BDrawMsgData[2]      ; 12345
BDrawMsgData[3]      ; 1: an assignment
```

`AProgRun[1],1` (run task 1 as thread 1) is [1] = 65734, [ProgRun](../17-user-program/02-program-execution/ProgRun.md) (198) + 65536 × index 1; [2] = 1; [3] = 1.

## See also

- [DrawMsg](DrawMsg.md) — whether a request waits, and from which block
- [DrawMsgErrCnt](DrawMsgErrCnt.md) — the scheme's skipped, refused and failed requests
- [Draw Control](00-overview.md) — how the controller mailbox works
