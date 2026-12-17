---
keyword: DrawConsole
summary: This scheme's console mailbox, 0 when empty, otherwise the ID of the MessageToConsole block whose message waits.
can_code: 977
availability:
- ci-master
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
  - 2147483647
  default: 0
  scaling: 1.0
  implemented: final
overrides: {}
last_updated: '2026-12-16'
doc_revision: '2026.12'
---
# DrawConsole

This scheme's console mailbox: 0 when it is empty, otherwise the ID of the MessageToConsole block whose message waits.

## Overview

A Draw Control scheme's **MessageToConsole** block sends a line to PCSuite's Draw Control log through a mailbox that holds one message. `DrawConsole` says whether the mailbox is full and which block filled it. The message itself is in [DrawConsData](DrawConsData.md). The axis prefix selects the scheme: `ADrawConsole` is the mailbox of the scheme on axis A.

PCSuite versions that support MessageToConsole poll and empty the mailbox in Tune mode while statuses are enabled and **Do not display scheme messages** is clear. When polling pauses, any pending message remains in the mailbox.

## How it works

- **Sending.** A block places a message only when `DrawConsole` reads 0. It writes the message into `DrawConsData` first, then its own block ID into `DrawConsole`. While `DrawConsole` is not 0, every message the scheme's blocks send is skipped; there is no queue.
- **Emptying.** PCSuite reads `DrawConsData` once `DrawConsole` is not 0, then writes 0 to `DrawConsole`. Write only 0: any other value makes the scheme's blocks treat the mailbox as full and skip their messages.
- **Clearing.** Loading a drawing, at power-on or after a download or an erase, sets `DrawConsole` of every scheme to 0. It is not saved to flash.

## Examples

```text
BDrawConsole         ; 0: axis B's mailbox is empty; 17: block 17's message waits
BDrawConsData[1]     ; that message's number
BDrawConsole=0       ; empty the mailbox once the message is read
```

## See also

- [DrawConsData](DrawConsData.md) — the message waiting in the mailbox
- [Draw Control](00-overview.md) — how the console mailbox works
