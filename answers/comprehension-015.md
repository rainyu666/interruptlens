# comprehension-015

isr_edge tests the bit, writes the flag-clear register expression and directly invokes gpio_chan[pin].cb(gpio_chan[pin].arg), then finishes through cortexm_isr_end. No NULL test or deferred-work queue occurs in this dispatcher. Callback installation is therefore a required precondition, without proving that every call is invalid or races.

Evidence: `cpu/cc26xx_cc13xx/periph/gpio.c`, lines 102–108; `cpu/cc26xx_cc13xx/periph/gpio.c`, lines 123–133.

## Reference Facts

```yaml
- fact_id: f1
  subject: isr_edge
  relation: READS
  object: GPIO->EVFLAGS
  certainty: observed
  conditions: []
  negated: false
- fact_id: f2
  subject: isr_edge
  relation: CALLS
  object: gpio_chan[pin].cb
  certainty: observed
  conditions:
  - pin event flag set
  negated: false
- fact_id: f3
  subject: isr_edge:callback dispatch
  relation: GUARDED_BY
  object: callback NULL test
  certainty: derived
  conditions: []
  negated: true
- fact_id: f4
  subject: isr_edge
  relation: CALLS
  object: cortexm_isr_end
  certainty: observed
  conditions: []
  negated: false
```
