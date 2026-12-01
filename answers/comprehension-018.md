# comprehension-018

The cb/arg stores precede the later _irq_enable call. _irq_enable computes GPTIMER_0A_IRQN + 2*tim, requests TIMER_IRQ_PRIO=1 and enables it. This ordering supports first-enable publication; it does not prove the IRQ was disabled on entry to a reinitialization.

Missing information: Initial NVIC enable/pending state, peripheral pending flags and global masks.

Evidence: `cpu/cc26xx_cc13xx/periph/timer.c`, lines 145–150; `cpu/cc26xx_cc13xx/periph/timer.c`, lines 183–198; `cpu/cc26xx_cc13xx/periph/timer.c`, lines 40–40; `cpu/cc26xx_cc13xx/periph/timer.c`, lines 69–82.

## Reference Facts

```yaml
- fact_id: f1
  subject: timer_init:callback stores
  relation: HAPPENS_BEFORE
  object: timer_init:_irq_enable
  certainty: derived
  conditions: []
  negated: false
- fact_id: f2
  subject: _irq_enable
  relation: ENABLES
  object: GPTIMER_0A_IRQN + 2*tim
  certainty: observed
  conditions: []
  negated: false
- fact_id: f3
  subject: _irq_enable
  relation: SETS_PRIORITY
  object: TIMER_IRQ_PRIO=1
  certainty: observed
  conditions: []
  negated: false
- fact_id: f4
  subject: isr_timer0_chan0
  relation: PREEMPTS
  object: timer_init reinitialization
  certainty: unknown
  conditions: []
  negated: false
```
