---
keyword: CIOfflineData
summary: Request and result fields for an offline register transaction on the selected axis.
availability:
- controller
- ci-master
can_code: 501
attributes:
  access: rw
  scope: axis
  flash: true
  type: array
  array_size: 6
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
last_updated: '2026-05-28'
doc_revision: '2026.06'
---
# CIOfflineData

Request and result fields for an offline register transaction on the selected axis.

## AGM800 / AGM800-EC

On AGM800 and AGM800-EC, prepare the request in [CIOfflineData](CIOfflineData.md) and execute `CIOfflineSend` on the same axis. The command uses mailbox 2 to access the remote register and waits for its own transaction to finish.

| Index | Meaning |
|---|---|
| [1] | Message type (0 to read, 1 to write) |
| [2] | Remote register address |
| [3] | Value to write |
| [4] | Value from the last successful read |
| [5] | Transaction result (zero for success, otherwise a remote or local error) |

Check the command reply and `CIOfflineData[5]` before using `CIOfflineData[4]`. Only a successful read updates [4]. After a failed read it still holds the previous value.

Execute [CIOfflineSend](CIOfflineSend.md) to submit the request.

## Example

Set `ACIOfflineData[2]` to the remote register address, then query it on the same axis.

```text
ACIOfflineData[1]=0
ACIOfflineSend
ACIOfflineData[5]   ; check the command reply and transaction result
ACIOfflineData[4]   ; use only after a successful read
```

## Standalone controllers

Standalone controllers access local FPGA registers directly. Set [1] to 0 or 1 for a 32-bit read or write, or 2 or 3 for a 16-bit read or write. A 16-bit read returns a signed value. Use its low 16 bits for an unsigned register. Check the command reply for the result.
