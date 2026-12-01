# comprehension-031

configure_i2c_irq uses IRQ_CONNECT with the instance IRQ, DT priority, i2c_cc32xx_isr and device argument, then irq_enable. On DATA/START, the ISR reads state and calls the matching read or write helper. Error and STOP paths instead signal completion.

Evidence: `drivers/i2c/i2c_cc32xx.c`, lines 406–413; `drivers/i2c/i2c_cc32xx.c`, lines 309–316.

## Reference Facts

```yaml
- fact_id: f1
  subject: i2c_cc32xx_isr
  relation: REGISTERED_AS
  object: DT_INST_IRQN(0)
  certainty: observed
  conditions: []
  negated: false
- fact_id: f2
  subject: configure_i2c_irq
  relation: ENABLES
  object: config->irq_no
  certainty: observed
  conditions: []
  negated: false
- fact_id: f3
  subject: i2c_cc32xx_isr
  relation: CALLS
  object: i2c_cc32xx_isr_handle_write
  certainty: observed
  conditions:
  - DATA/START status and WRITE_MODE
  negated: false
- fact_id: f4
  subject: i2c_cc32xx_isr
  relation: CALLS
  object: i2c_cc32xx_isr_handle_read
  certainty: observed
  conditions:
  - DATA/START status and READ_MODE
  negated: false
```
