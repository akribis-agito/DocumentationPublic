---
keyword: CiLinkSpeed
summary: Requested speed for the next Central-i connection on this port, in Mbps.
can_code: 976
availability:
- ci-master
attributes:
  access: rw
  scope: axis
  flash: true
  type: scalar
  array_size: 1
  data_type: int32
  ok_in_motion: true
  ok_motor_on: true
  units: none
  range:
  - 10
  - 20
  default: 10
  scaling: 1.0
  implemented: final
overrides: {}
last_updated: '2026-12-24'
doc_revision: '2026.12'
---
# CiLinkSpeed

Requested speed for the next Central-i connection on this port, in Mbps.

## Overview

`CiLinkSpeed` sets the link speed this axis's port uses the next time it connects, whether through [CIConnect](CIConnect.md) or at start-up through [CIAutoConnect](CIAutoConnect.md). The accepted values are 10 and 20 Mbps. Each port has its own setting. `Save` stores it with the port parameters. The factory default is 10 Mbps, which also applies when a saved parameter set predates this keyword or holds an invalid value.

Reading `CiLinkSpeed` returns the requested speed, not the speed of the live link. Read [CIStatus](CIStatus.md)`[7]` for the speed the link runs at, and `CIStatus[1]` for the connection state.

## How it works

- **When it can be set.** Only while the port is disconnected and has no pending connection request (`CIStatus[1] = 0`). A write while the port is connecting, connected or in fault returns error `214`. A value other than 10 or 20 returns error `14`. A parameter `Load` leaves the value of a connecting or connected port unchanged.
- **What 20 Mbps needs.** The FPGA of the master and the FPGA of the remote must both support it. The firmware asks both at every connection. AGM800-EC needs an FPGA version that supports 20 Mbps. AGM800 runs at 10 Mbps only.
- **How the speed changes.** Every connection starts at 10 Mbps. After the remote is identified, the master and the remote change to 20 Mbps together. If the change fails, the port goes to fault with `CIStatus[6]` = 15 or 16.
- **Return to 10 Mbps.** A remote returns to 10 Mbps by itself when it loses its master, also after [CIDisconnect](CIDisconnect.md), so it needs no power cycle. If a connection failed during the change to 20 Mbps, this takes about 1 s. A [CIConnect](CIConnect.md) before then can end with `CIStatus[6] = 8`; connect again.

### When 20 Mbps is not supported

The port does not connect at 10 Mbps instead. Set `CiLinkSpeed` to 10 to connect.

| Not supported by | [CIConnect](CIConnect.md) | Start-up with [CIAutoConnect](CIAutoConnect.md) |
|---|---|---|
| The master | Returns error `237` and leaves the port state unchanged | Fault without attempting the link: `CIStatus[1] = 2`, `CIStatus[6] = 6` |
| The remote | Fault during the connection: `CIStatus[1] = 2`, `CIStatus[6] = 17` | The same fault |

Earlier firmware supports only 10 Mbps. It refuses every 20 Mbps request as in the first row.

## Examples

Change a connected port to 20 Mbps, with the motor off:

```text
ACIDisconnect        ; the speed can be set only while disconnected
ACiLinkSpeed=20      ; request 20 Mbps
ACIConnect           ; connect
ACIStatus[1]         ; poll until 3 = connected
ACIStatus[7]         ; 20 = the link runs at 20 Mbps
```

Recover a port that faulted at start-up on an unsupported speed request:

```text
ACIDisconnect        ; clear the port fault
ACiLinkSpeed=10      ; request 10 Mbps
ACIConnect           ; connect now; Save to keep 10 Mbps for the next start-up
```

## See also

- [CIConnect](CIConnect.md) — connect at the requested speed
- [CIAutoConnect](CIAutoConnect.md) — connect at start-up at the requested speed
- [CIDisconnect](CIDisconnect.md) — clear a port fault before changing the request
- [CIStatus](CIStatus.md) — connection state, link speed and error code
