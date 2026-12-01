# comprehension-001

ISR(USCI_A0,uart0_rx_interrupt) maps to USCI_A0_VECTOR in the selected macro branch. The handler acts on UCA0IV==2; an RX error consumes the buffer without callback, while the non-error path reads the character and invokes a nonnull uart0_input_handler. A nonzero callback result triggers LPM4_EXIT.

Evidence: `arch/cpu/msp430/isr_compat.h`, lines 61–65; `arch/cpu/msp430/f5xxx/uart0.c`, lines 101–117.

## Reference Facts

```yaml
- fact_id: f1
  subject: uart0_rx_interrupt
  relation: REGISTERED_AS
  object: USCI_A0_VECTOR
  certainty: derived
  conditions:
  - selected GCC ISR macro branch
  negated: false
- fact_id: f2
  subject: uart0_rx_interrupt
  relation: CALLS
  object: uart0_input_handler
  certainty: observed
  conditions:
  - UCA0IV==2 && !(UCA0STAT & UCRXERR) && callback != NULL
  negated: false
```
