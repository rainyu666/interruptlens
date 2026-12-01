# comprehension-012

gpio_init_int separately stores gpio_chan[pin].cb and .arg. isr_edge reads both in an indirect callback invocation. No atomic pair publication or local critical section surrounds the two stores; this observation alone does not establish a runtime race.

Evidence: `cpu/cc26xx_cc13xx/periph/gpio.c`, lines 26–33; `cpu/cc26xx_cc13xx/periph/gpio.c`, lines 98–108; `cpu/cc26xx_cc13xx/periph/gpio.c`, lines 123–130.

## Reference Facts

```yaml
- fact_id: f1
  subject: gpio_init_int
  relation: WRITES
  object: gpio_chan[pin].cb
  certainty: observed
  conditions: []
  negated: false
- fact_id: f2
  subject: gpio_init_int
  relation: WRITES
  object: gpio_chan[pin].arg
  certainty: observed
  conditions: []
  negated: false
- fact_id: f3
  subject: isr_edge
  relation: READS
  object: gpio_chan[pin].cb
  certainty: observed
  conditions: []
  negated: false
- fact_id: f4
  subject: isr_edge
  relation: READS
  object: gpio_chan[pin].arg
  certainty: observed
  conditions: []
  negated: false
```
