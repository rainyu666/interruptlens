# comprehension-005

Only UCA0IV==2 enters the RX branch. With UCRXERR, the buffer is read to clear error flags and no callback is called. Otherwise the character is read; a nonnull callback receives it. LPM4_EXIT occurs only if that callback returns nonzero; a NULL callback or zero result does not take that exit path.

Evidence: `arch/cpu/msp430/f5xxx/uart0.c`, lines 101–109; `arch/cpu/msp430/f5xxx/uart0.c`, lines 110–117.

## Reference Facts

```yaml
- fact_id: f1
  subject: uart0_rx_interrupt
  relation: READS
  object: UCA0RXBUF
  certainty: observed
  conditions:
  - UCA0IV==2; error or non-error branch
  negated: false
- fact_id: f2
  subject: uart0_rx_interrupt
  relation: CALLS
  object: uart0_input_handler(c)
  certainty: observed
  conditions:
  - RX vector cause, no RX error and callback nonnull
  negated: false
- fact_id: f3
  subject: uart0_rx_interrupt
  relation: CALLS
  object: LPM4_EXIT
  certainty: observed
  conditions:
  - callback invoked and returns nonzero
  negated: false
```
