# comprehension-013

Controller NVIC enable occurs first, then flank configuration and the cb/arg stores, flag clearing, and per-pin enable. Publication precedes the final per-pin enable, but that is not blanket exclusion: reinitialization may start with the pin already enabled, and other pins share the IRQ.

Missing information: Initial per-pin enable and pending flags, other active pins, and global mask state.

Evidence: `cpu/cc26xx_cc13xx/periph/gpio.c`, lines 90–110; `cpu/cc26xx_cc13xx/periph/gpio.c`, lines 113–130.

## Reference Facts

```yaml
- fact_id: f1
  subject: gpio_init_int:NVIC_EnableIRQ
  relation: HAPPENS_BEFORE
  object: gpio_init_int:callback stores
  certainty: derived
  conditions: []
  negated: false
- fact_id: f2
  subject: gpio_init_int:callback stores
  relation: HAPPENS_BEFORE
  object: gpio_init_int:gpio_irq_enable
  certainty: derived
  conditions: []
  negated: false
- fact_id: f3
  subject: isr_edge
  relation: PREEMPTS
  object: gpio_init_int:callback stores
  certainty: unknown
  conditions: []
  negated: false
```
