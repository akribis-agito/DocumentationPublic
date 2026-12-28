---
keyword: CiLinkSpeed
summary: 此端口下次建立 Central-i 连接时请求使用的速率，单位为 Mbps。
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
language: zh-CN
---
# CiLinkSpeed

本端口下次 Central-i 连接时请求使用的速率，单位为 Mbps。

## 概述

`CiLinkSpeed` 设置本轴端口下次连接时使用的链路速率，无论是通过 [CIConnect](CIConnect.md) 连接，还是在启动时通过 [CIAutoConnect](CIAutoConnect.md) 连接。允许的值为 10 和 20 Mbps。各端口独立配置。`Save` 会将速率与端口参数一起保存。出厂默认值为 10 Mbps。加载引入此关键字之前保存的参数，或保存值无效时，也使用 10 Mbps。

读取 `CiLinkSpeed` 返回的是请求的速率，而不是当前链路的速率。请读取 [CIStatus](CIStatus.md)`[7]` 查看链路的实际速率，读取 `CIStatus[1]` 查看连接状态。

## 工作原理

- **何时可以设置。** 仅当端口已断开且没有待处理的连接请求（`CIStatus[1] = 0`）时可以设置。端口正在连接、已连接或处于故障状态时写入，返回错误 `214`。写入 10 和 20 以外的值，返回错误 `14`。参数 `Load` 不会改变正在连接或已连接端口的值。
- **20 Mbps 的条件。** 主站的 FPGA 和远程单元的 FPGA 都必须支持 20 Mbps。固件在每次连接时向两者查询。AGM800-EC 需要支持 20 Mbps 的 FPGA 版本。AGM800 仅以 10 Mbps 运行。
- **速率如何切换。** 每次连接都从 10 Mbps 开始。识别远程单元后，主站与远程单元一起切换到 20 Mbps。如果切换失败，端口进入故障状态，`CIStatus[6]` = 15 或 16。
- **恢复到 10 Mbps。** 远程单元失去主站时会自行恢复到 10 Mbps，执行 [CIDisconnect](CIDisconnect.md) 后也是如此，因此无需重新上电。如果连接在切换到 20 Mbps 的过程中失败，恢复约需 1 秒。在此之前执行 [CIConnect](CIConnect.md)，可能以 `CIStatus[6] = 8` 结束；请重新连接。

### 不支持 20 Mbps 时

端口不会改用 10 Mbps 连接。要建立连接，请将 `CiLinkSpeed` 设为 10。

| 不支持的一方 | [CIConnect](CIConnect.md) | 启动时通过 [CIAutoConnect](CIAutoConnect.md) 连接 |
|---|---|---|
| 主站 | 返回错误 `237`，端口状态不变 | 不尝试建立链路，直接进入故障状态：`CIStatus[1] = 2`，`CIStatus[6] = 6` |
| 远程单元 | 连接过程中进入故障状态：`CIStatus[1] = 2`，`CIStatus[6] = 17` | 同样的故障 |

较早的固件仅支持 10 Mbps，会按第一行的方式拒绝所有 20 Mbps 请求。

## 示例

将已连接的端口改为 20 Mbps（电机须关闭）：

```text
ACIDisconnect        ; the speed can be set only while disconnected
ACiLinkSpeed=20      ; request 20 Mbps
ACIConnect           ; connect
ACIStatus[1]         ; poll until 3 = connected
ACIStatus[7]         ; 20 = the link runs at 20 Mbps
```

恢复启动时因请求速率不受支持而进入故障状态的端口：

```text
ACIDisconnect        ; clear the port fault
ACiLinkSpeed=10      ; request 10 Mbps
ACIConnect           ; connect now; Save to keep 10 Mbps for the next start-up
```

## 另请参阅

- [CIConnect](CIConnect.md) — 以请求的速率连接
- [CIAutoConnect](CIAutoConnect.md) — 启动时以请求的速率连接
- [CIDisconnect](CIDisconnect.md) — 更改请求前清除端口故障
- [CIStatus](CIStatus.md) — 连接状态、链路速率和错误码
