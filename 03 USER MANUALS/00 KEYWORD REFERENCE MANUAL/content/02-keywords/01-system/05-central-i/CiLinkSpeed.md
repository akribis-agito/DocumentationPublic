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
last_updated: '2026-12-11'
doc_revision: '2026.12'
---
# CiLinkSpeed

Requested speed for the next Central-i connection on this port, in Mbps.

## Overview

`CiLinkSpeed` sets the link speed that this axis's port requests the next time it connects, whether through [CIConnect](CIConnect.md) or at start-up through [CIAutoConnect](CIAutoConnect.md). The accepted values are 10 and 20 Mbps. Each port has its own setting. `Save` stores it with the port parameters. The factory default is 10 Mbps, which also applies when a saved parameter set predates this keyword or holds an invalid value.

Reading `CiLinkSpeed` returns the requested speed, not the speed of the live link. Read [CIStatus](CIStatus.md)`[1]` to check the connection.

## How it works

- **When it can be set.** Only while the port is disconnected and has no pending connection request (`CIStatus[1] = 0`). A write while the port is connecting, connected or in fault returns error `214`. A value other than 10 or 20 returns error `14`. A parameter `Load` leaves the value of a connecting or connected port unchanged.
- **When it is checked.** The speed is checked as a connection starts. Firmware with only 10 Mbps support refuses a 20 Mbps request:
  - [CIConnect](CIConnect.md) returns error `237` and leaves the port state unchanged.
  - At start-up, an auto-connect port with an unsupported request goes to fault without attempting the link: `CIStatus[1] = 2` and `CIStatus[6] = 6`.

## Examples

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
- [CIStatus](CIStatus.md) — connection state and error code
