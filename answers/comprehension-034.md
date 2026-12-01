# comprehension-034

Both fields are struct k_sem. mutex starts at count 1 and surrounds ordinary transfers; transfer_complete starts at 0, is taken after priming and given by the ISR. This is caller serialization plus completion handoff, not proof of IRQ exclusion or blanket protection of every field.

Evidence: `drivers/i2c/i2c_cc32xx.c`, lines 71–79; `drivers/i2c/i2c_cc32xx.c`, lines 346–347; `drivers/i2c/i2c_cc32xx.c`, lines 166–189; `drivers/i2c/i2c_cc32xx.c`, lines 301–307.

## Reference Facts

```yaml
- fact_id: f1
  subject: data->mutex
  relation: REGISTERED_AS
  object: struct k_sem
  certainty: observed
  conditions: []
  negated: false
- fact_id: f2
  subject: i2c_cc32xx_transfer:ordinary caller interval
  relation: GUARDED_BY
  object: data->mutex
  certainty: derived
  conditions: []
  negated: false
- fact_id: f3
  subject: i2c_cc32xx_transfer
  relation: WAITS_FOR
  object: data->transfer_complete
  certainty: observed
  conditions: []
  negated: false
- fact_id: f4
  subject: i2c_cc32xx_isr
  relation: SIGNALS
  object: data->transfer_complete
  certainty: observed
  conditions: []
  negated: false
```
