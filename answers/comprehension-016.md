# comprehension-016

The Timer 0 subtimer A vector names isr_timer0_chan0, whose wrapper calls irq_handler(0,0). irq_handler latches masked MIS flags, clears them and invokes isr_ctx[0].cb only when the channel flag is present.

Evidence: `cpu/cc26xx_cc13xx/vectors.c`, lines 85–90; `cpu/cc26xx_cc13xx/periph/timer.c`, lines 277–299.

## Reference Facts

```yaml
- fact_id: f1
  subject: isr_timer0_chan0
  relation: REGISTERED_AS
  object: Timer 0 subtimer A vector_cpu entry
  certainty: observed
  conditions: []
  negated: false
- fact_id: f2
  subject: isr_timer0_chan0
  relation: CALLS
  object: irq_handler(0,0)
  certainty: observed
  conditions: []
  negated: false
- fact_id: f3
  subject: irq_handler
  relation: CALLS
  object: isr_ctx[tim].cb
  certainty: observed
  conditions:
  - mis & chn_isr_cfg[channel].flag
  negated: false
```
