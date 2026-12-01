# comprehension-019

irq_handler clears the channel IMR bit before invoking the callback. timer_set_absolute programs the match value and sets that mask bit; timer_clear clears it. These operations manage match delivery, and do not establish an IRQ-disable critical section around the initialization cb/arg stores.

Evidence: `cpu/cc26xx_cc13xx/periph/timer.c`, lines 145–150; `cpu/cc26xx_cc13xx/periph/timer.c`, lines 201–234; `cpu/cc26xx_cc13xx/periph/timer.c`, lines 284–292.

## Reference Facts

```yaml
- fact_id: f1
  subject: irq_handler
  relation: DISABLES
  object: dev(tim)->IMR channel flag
  certainty: observed
  conditions:
  - matched channel flag
  negated: false
- fact_id: f2
  subject: timer_set_absolute
  relation: ENABLES
  object: dev(tim)->IMR channel flag
  certainty: observed
  conditions: []
  negated: false
- fact_id: f3
  subject: timer_clear
  relation: DISABLES
  object: dev(tim)->IMR channel flag
  certainty: observed
  conditions: []
  negated: false
- fact_id: f4
  subject: timer_init:callback stores
  relation: GUARDED_BY
  object: IRQ-disable critical section
  certainty: derived
  conditions: []
  negated: true
```
