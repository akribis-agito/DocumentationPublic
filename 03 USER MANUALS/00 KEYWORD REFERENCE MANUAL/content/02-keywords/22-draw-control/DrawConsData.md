---
keyword: DrawConsData
summary: The message waiting in this scheme's console mailbox, [1] its message number, [2..6] up to five values.
can_code: 978
availability:
- ci-master
attributes:
  access: ro
  scope: axis
  flash: false
  type: array
  array_size: 7
  data_type: float64
  ok_in_motion: true
  ok_motor_on: true
  units: none
  range: null
  default: 0.0
  scaling: 1.0
  implemented: final
overrides: {}
last_updated: '2026-12-16'
doc_revision: '2026.12'
---
# DrawConsData

The message waiting in this scheme's console mailbox: [1] its message number, [2..6] up to five values.

## Overview

`DrawConsData` holds the message that a Draw Control scheme's **MessageToConsole** block left for PCSuite. It is valid while [DrawConsole](DrawConsole.md) is not 0. The axis prefix selects the scheme: `ADrawConsData` belongs to the scheme on axis A.

`DrawConsData` is read-only over the communication link: only the scheme's blocks write it. A write returns error `23`.

## How it works

| Index | Contents |
|---|---|
| 1 | The message number. The scheme counts every Send of its MessageToConsole blocks, whether the message was placed or skipped, so a gap in the numbers shows skipped messages |
| 2..6 | The values of the message's expressions, in the order of its placeholders. PCSuite formats each one as its placeholder says |

A message with fewer than five values does not write the indexes it does not use, so they may still hold an earlier message's values.

Loading a drawing, at power-on or after a download or an erase, sets every index of every scheme to 0. `DrawConsData` is not saved to flash.

## Examples

```text
BDrawConsole         ; 17: block 17's message waits in axis B's mailbox
BDrawConsData[1]     ; its message number
BDrawConsData[2]     ; the value of its first placeholder
BDrawConsole=0       ; empty the mailbox
```

## See also

- [DrawConsole](DrawConsole.md) — whether a message waits, and from which block
- [Draw Control](00-overview.md) — how the console mailbox works
