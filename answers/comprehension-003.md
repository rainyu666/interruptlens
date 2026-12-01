# comprehension-003

uart0_init enables RX through UCA0IE |= UCRXIE, but it does not install the callback. The setter separately assigns it without local IRQ masking. The bundle gives no call order, global mask or nesting state, so preemption of replacement cannot be decided unconditionally. Callback installation before enable must not be assumed.

Missing information: Application call order, global interrupt masks and runtime pending state.

Evidence: `arch/cpu/msp430/f5xxx/uart0.c`, lines 74–99; `arch/cpu/msp430/f5xxx/uart0.c`, lines 53–57.

## Reference Facts

```yaml
- fact_id: f1
  subject: uart0_init
  relation: ENABLES
  object: UCA0 RX interrupt
  certainty: observed
  conditions: []
  negated: false
- fact_id: f2
  subject: uart0_init
  relation: WRITES
  object: uart0_input_handler
  certainty: derived
  conditions: []
  negated: true
- fact_id: f3
  subject: uart0_rx_interrupt
  relation: PREEMPTS
  object: uart0_set_input
  certainty: unknown
  conditions: []
  negated: false
```
