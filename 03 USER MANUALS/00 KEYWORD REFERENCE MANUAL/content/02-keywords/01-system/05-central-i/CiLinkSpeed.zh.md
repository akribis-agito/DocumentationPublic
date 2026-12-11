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
language: zh-CN
---
# CiLinkSpeed

本端口下次 Central-i 连接时请求使用的速率，单位为 Mbps。

## 概述

`CiLinkSpeed` 设置本轴端口下次连接时请求使用的链路速率，无论是通过 [CIConnect](CIConnect.md) 连接，还是在启动时通过 [CIAutoConnect](CIAutoConnect.md) 连接。允许的值为 10 和 20 Mbps。各端口独立配置。`Save` 会将速率与端口参数一起保存。出厂默认值为 10 Mbps。加载引入此关键字之前保存的参数，或保存值无效时，也使用 10 Mbps。

读取 `CiLinkSpeed` 返回的是请求的速率，而不是当前链路的速率。请读取 [CIStatus](CIStatus.md)`[1]` 查看连接状态。

## 工作原理

- **何时可以设置。** 仅当端口已断开且没有待处理的连接请求（`CIStatus[1] = 0`）时可以设置。端口正在连接、已连接或处于故障状态时写入，返回错误 `214`。写入 10 和 20 以外的值，返回错误 `14`。参数 `Load` 不会改变正在连接或已连接端口的值。
- **何时检查。** 连接开始时检查速率。仅支持 10 Mbps 的固件会拒绝 20 Mbps 的请求：
  - [CIConnect](CIConnect.md) 返回错误 `237`，端口状态不变。
  - 启动时，请求速率不受支持的自动连接端口不会尝试建立链路，而是进入故障状态：`CIStatus[1] = 2`，`CIStatus[6] = 6`。

## 示例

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
- [CIStatus](CIStatus.md) — 连接状态和错误码
