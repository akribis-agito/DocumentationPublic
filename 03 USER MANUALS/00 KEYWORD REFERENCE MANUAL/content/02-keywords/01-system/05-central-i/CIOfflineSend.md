---
keyword: CIOfflineSend
summary: Execute an offline register transaction on the selected axis.
availability:
- controller
- ci-master
can_code: 502
attributes:
  access: ro
  scope: axis
  flash: false
  type: scalar
  array_size: 1
  data_type: int32
  ok_in_motion: true
  ok_motor_on: true
  units: func
  range:
  - 0
  - 0
  default: 0
  scaling: 1.0
  implemented: final
overrides: {}
last_updated: '2026-11-29'
doc_revision: '2026.11'
---
# CIOfflineSend

Execute an offline register transaction on the selected axis.

## AGM800 / AGM800-EC

On AGM800 and AGM800-EC, prepare the request in [CIOfflineData](CIOfflineData.md) and execute `CIOfflineSend` on the same axis. The command uses mailbox 2 to access the remote register and waits for its own transaction to finish.

Check the command reply and `CIOfflineData[5]` before using `CIOfflineData[4]`. Only a successful read updates [4]. After a failed read it still holds the previous value.

An inactive port returns error 159. A full or stopped queue returns error 151. After a timeout, CRC fault or malformed reply, a new request on an idle, connected hardware port attempts to clear the old transaction before sending. If recovery times out, the command returns error 151. A later request can try again. The caller decides whether to retry a failed write. Admitted transactions appear in [OfflineBLog](OfflineBLog.md) when they finish.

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
