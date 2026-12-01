# comprehension-011

vector_cpu contains isr_edge at the AON edge-detect entry. With GPIO IRQ support enabled, isr_edge loops over pins, tests EVFLAGS, clears the flagged bit and calls gpio_chan[pin].cb with its argument. It then calls cortexm_isr_end.

Evidence: `cpu/cc26xx_cc13xx/vectors.c`, lines 72–76; `cpu/cc26xx_cc13xx/periph/gpio.c`, lines 123–133.

## Reference Facts

```yaml
- fact_id: f1
  subject: isr_edge
  relation: REGISTERED_AS
  object: AON edge-detect vector_cpu entry
  certainty: observed
  conditions: []
  negated: false
- fact_id: f2
  subject: isr_edge
  relation: CALLS
  object: gpio_chan[pin].cb
  certainty: observed
  conditions:
  - GPIO->EVFLAGS & (1UL << pin)
  negated: false
- fact_id: f3
  subject: isr_edge
  relation: CALLS
  object: cortexm_isr_end
  certainty: observed
  conditions: []
  negated: false
```
