---
keyword: DrawMsg
summary: This scheme's controller mailbox, 0 when empty, otherwise the ID of the MessageToController block whose request waits.
can_code: 983
availability:
- ci-master
attributes:
  access: ro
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
  - 2147483647
  default: 0
  scaling: 1.0
  implemented: final
overrides: {}
last_updated: '2026-12-17'
doc_revision: '2026.12'
---
# DrawMsg

This scheme's controller mailbox: 0 when it is empty, otherwise the ID of the MessageToController block whose request waits.

## Overview

A Draw Control scheme's **MessageToController** block asks the controller to run an assignment or a command, as if it were typed in the terminal, through a mailbox that holds one request. `DrawMsg` says whether the mailbox is full and which block filled it. The request itself is in [DrawMsgData](DrawMsgData.md). The axis prefix selects the scheme: `ADrawMsg` is the mailbox of the scheme on axis A.

`DrawMsg` is read-only over the communication link: the scheme's blocks fill it and the controller empties it. A write returns error `23`.

## How it works

- **Sending.** A block places a request only when `DrawMsg` reads 0. It writes the request into `DrawMsgData` first, then its own block ID into `DrawMsg`. While `DrawMsg` is not 0, a request the scheme's blocks send is skipped: the controller writes error `343` to [ErrLog](../07-status-and-faults/ErrLog.md) and adds 1 to [DrawMsgErrCnt](DrawMsgErrCnt.md). There is no queue.
- **Running.** The controller's main loop takes one waiting request per pass, from each scheme in turn. It copies the request, sets `DrawMsg` to 0 so that the scheme can place its next request, and runs it.
- **Clearing.** Loading a drawing, at power-on or after a download or an erase, sets `DrawMsg` of every scheme to 0. It is not saved to flash.

## Examples

```text
BDrawMsg             ; 0: axis B's mailbox is empty; otherwise the ID of the block whose request has not run yet
BDrawMsgData[1]      ; the complex CAN code of the scheme's last request
BDrawMsgErrCnt       ; how many of the scheme's requests were skipped, refused or failed
```

## See also

- [DrawMsgData](DrawMsgData.md) — the request in the mailbox
- [DrawMsgErrCnt](DrawMsgErrCnt.md) — the scheme's skipped, refused and failed requests
- [Draw Control](00-overview.md) — how the controller mailbox works
