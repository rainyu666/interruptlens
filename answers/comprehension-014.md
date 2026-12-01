# comprehension-014

gpio_irq_disable can clear the per-pin edge IRQ enable bit. gpio_init_int does not call it before replacing cb and arg, and enables the controller IRQ before those stores. First initialization may be safe under additional initial-state assumptions, but an update guard is not established by this function.

Evidence: `cpu/cc26xx_cc13xx/periph/gpio.c`, lines 90–110; `cpu/cc26xx_cc13xx/periph/gpio.c`, lines 113–121.

## Reference Facts

```yaml
- fact_id: f1
  subject: gpio_irq_disable
  relation: DISABLES
  object: IOCFG_EDGEIRQ_ENABLE for pin
  certainty: observed
  conditions: []
  negated: false
- fact_id: f2
  subject: gpio_init_int:callback stores
  relation: GUARDED_BY
  object: gpio_irq_disable/enable interval
  certainty: derived
  conditions: []
  negated: true
```
