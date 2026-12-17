---
keyword: DrawMsgErrCnt
summary: How many of this scheme's MessageToController requests were skipped, refused or failed since the drawing loaded.
can_code: 984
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
# DrawMsgErrCnt

How many of this scheme's MessageToController requests were skipped, refused or failed since the drawing loaded.

## Overview

A Draw Control scheme's **MessageToController** request sends no reply to any client, so a request that does not run shows only in [ErrLog](../07-status-and-faults/ErrLog.md) and in `DrawMsgErrCnt`. The axis prefix selects the scheme: `ADrawMsgErrCnt` counts the requests of the scheme on axis A.

`DrawMsgErrCnt` is read-only over the communication link. A write returns error `23`.

## How it works

`DrawMsgErrCnt` adds 1, and ErrLog gains an entry with the error code, each time one of the scheme's requests:

| The request | Error code in ErrLog |
|---|---|
| is skipped, because [DrawMsg](DrawMsg.md) still holds the previous request | `343` |
| is refused, because the controller cannot read it (see [DrawMsgData](DrawMsgData.md)) | `13`, `2` or `3` |
| is refused or fails when it runs | the error the same line typed in the terminal returns |

The count stops at 2147483647. Loading a drawing, at power-on or after a download or an erase, sets it to 0 for every scheme. It is not saved to flash.

## Examples

```text
BDrawMsgErrCnt       ; 0: every request of axis B's scheme has run without an error
BDrawMsgData[1]      ; the complex CAN code of the scheme's last request
```

## See also

- [DrawMsg](DrawMsg.md) — whether a request waits, and from which block
- [DrawMsgData](DrawMsgData.md) — the request in the mailbox
- [ErrLog](../07-status-and-faults/ErrLog.md) — the error log
- [Draw Control](00-overview.md) — how the controller mailbox works
