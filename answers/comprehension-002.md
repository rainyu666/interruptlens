# comprehension-002

uart0_set_input stores uart0_input_handler. uart0_rx_interrupt reads it in a NULL test and an indirect call on the non-error RX path. This is a shared function pointer; the bundle does not establish atomic replacement or the caller timing.

Missing information: Pointer store atomicity and registration call timing.

Evidence: `arch/cpu/msp430/f5xxx/uart0.c`, lines 42–56; `arch/cpu/msp430/f5xxx/uart0.c`, lines 105–114.

## Reference Facts

```yaml
- fact_id: f1
  subject: uart0_set_input
  relation: WRITES
  object: uart0_input_handler
  certainty: observed
  conditions: []
  negated: false
- fact_id: f2
  subject: uart0_rx_interrupt
  relation: READS
  object: uart0_input_handler
  certainty: observed
  conditions:
  - non-error RX path
  negated: false
```
