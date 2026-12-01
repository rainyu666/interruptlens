# comprehension-033

mutex is a k_sem used to serialize ordinary transfer callers. The ISR never takes it and signals a different semaphore, transfer_complete. IRQ configuration enables the interrupt. The thread can wait for ISR completion while holding mutex; holding that semaphore does not itself mask the IRQ. Actual interrupt timing and nesting are not determined.

Missing information: Actual pending interrupts, mask state, and resolved devicetree priority/nesting configuration.

Evidence: `drivers/i2c/i2c_cc32xx.c`, lines 160–189; `drivers/i2c/i2c_cc32xx.c`, lines 282–323; `drivers/i2c/i2c_cc32xx.c`, lines 406–413.

## Reference Facts

```yaml
- fact_id: f1
  subject: i2c_cc32xx_transfer
  relation: WAITS_FOR
  object: data->mutex
  certainty: observed
  conditions: []
  negated: false
- fact_id: f2
  subject: i2c_cc32xx_transfer
  relation: WAITS_FOR
  object: data->transfer_complete
  certainty: observed
  conditions: []
  negated: false
- fact_id: f3
  subject: i2c_cc32xx_isr
  relation: SIGNALS
  object: data->transfer_complete
  certainty: observed
  conditions: []
  negated: false
- fact_id: f4
  subject: i2c_cc32xx_isr
  relation: WAITS_FOR
  object: data->mutex
  certainty: derived
  conditions: []
  negated: true
- fact_id: f5
  subject: i2c_cc32xx_isr
  relation: PREEMPTS
  object: i2c_cc32xx_transfer
  certainty: unknown
  conditions: []
  negated: false
```
