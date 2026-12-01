# comprehension-017

timer_init writes isr_ctx[tim].cb and .arg; irq_handler reads both when invoking the callback. isr_ctx is a software array, whereas dev(tim)->IMR is a peripheral interrupt-mask register; they must not be conflated.

Evidence: `cpu/cc26xx_cc13xx/periph/timer.c`, lines 59–62; `cpu/cc26xx_cc13xx/periph/timer.c`, lines 145–150; `cpu/cc26xx_cc13xx/periph/timer.c`, lines 284–292.

## Reference Facts

```yaml
- fact_id: f1
  subject: timer_init
  relation: WRITES
  object: isr_ctx[tim].cb
  certainty: observed
  conditions: []
  negated: false
- fact_id: f2
  subject: timer_init
  relation: WRITES
  object: isr_ctx[tim].arg
  certainty: observed
  conditions: []
  negated: false
- fact_id: f3
  subject: irq_handler
  relation: READS
  object: isr_ctx[tim].cb
  certainty: observed
  conditions: []
  negated: false
- fact_id: f4
  subject: irq_handler
  relation: READS
  object: isr_ctx[tim].arg
  certainty: observed
  conditions: []
  negated: false
```
