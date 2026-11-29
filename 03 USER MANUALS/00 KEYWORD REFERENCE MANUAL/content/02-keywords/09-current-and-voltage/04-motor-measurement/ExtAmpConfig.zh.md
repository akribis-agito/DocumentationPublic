---
keyword: ExtAmpConfig
summary: 外部功率放大器的电流反馈比例及各相指令、反馈偏置。
can_code: 866
availability:
- controller
- ci-master
attributes:
  access: rw
  scope: axis
  flash: true
  type: array
  array_size: 6
  data_type: float32
  ok_in_motion: true
  ok_motor_on: true
  units: none
  range:
  - -4000.0
  - 4000.0
  default: 0.0
  scaling: 1.0
  implemented: final
overrides: {}
last_updated: '2026-11-24'
doc_revision: '2026.11'
language: zh-CN
---
# ExtAmpConfig

外部功率放大器的电流反馈比例及各相指令、反馈偏置。

各项设置适用的硬件如下。保存配置后，设置可在重新上电时恢复。

| 索引 | 参数 | 单位或含义 | 默认值 |
| --- | --- | --- | --- |
| 1 | 两相共用的电流反馈比例 | 适用于 ADP03、ADP04 和 ADP05。每个输入计数对应的反馈电流变化量，单位为 mA。符号决定反馈极性。 | 参数默认值为 0。适配器上电时，若该值为 0，则设为 −1.049041748046875。 |
| 2 | A 相指令偏置 | 加到该相指令上的电流，单位为 mA（AmpType = 8） | 0 mA |
| 3 | B 相指令偏置 | 加到该相指令上的电流，单位为 mA（AmpType = 8） | 0 mA |
| 4 | A 相反馈零点偏置 | 从该相反馈电流中减去，单位为 mA（ADP05） | 0 mA |
| 5 | B 相反馈零点偏置 | 从该相反馈电流中减去，单位为 mA（ADP05） | 0 mA |

若已设置非零比例，适配器上电时会保留该值。在 ADP05 上，两相分别使用各自的反馈偏置。若一相设置 +25 mA，换算后的该相反馈电流将减去 25 mA。
