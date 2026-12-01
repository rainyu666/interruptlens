# comprehension-020

timer_set_absolute clears stale channel status, programs the match register and unmasks the channel. The vector wrapper reaches irq_handler, which snapshots masked MIS, clears it, and, when the flag matches, masks the channel before invoking cb(arg,channel). Re-arming requires setting the mask again, possibly from the callback; repeated delivery is not automatic.

Evidence: `cpu/cc26xx_cc13xx/periph/timer.c`, lines 201–222; `cpu/cc26xx_cc13xx/periph/timer.c`, lines 277–299.

## Reference Facts

```yaml
- fact_id: f1
  subject: timer_set_absolute
  relation: ENABLES
  object: dev(tim)->IMR channel flag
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
  subject: irq_handler:clear latched flags
  relation: HAPPENS_BEFORE
  object: irq_handler:callback
  certainty: derived
  conditions:
  - channel flag present
  negated: false
- fact_id: f4
  subject: irq_handler:mask channel
  relation: HAPPENS_BEFORE
  object: irq_handler:callback
  certainty: derived
  conditions:
  - channel flag present
  negated: false
- fact_id: f5
  subject: irq_handler
  relation: CALLS
  object: isr_ctx[tim].cb
  certainty: observed
  conditions:
  - channel flag present
  negated: false
```
