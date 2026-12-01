# comprehension-004

The NULL test gates callback invocation, not setter execution. The setter contains only an assignment and no local interrupt-disable/restore pair. A caller might provide synchronization, but neither a local guard nor atomic pointer replacement follows from this source.

Missing information: External caller synchronization and pointer atomicity.

Evidence: `arch/cpu/msp430/f5xxx/uart0.c`, lines 53–57; `arch/cpu/msp430/f5xxx/uart0.c`, lines 105–115.

## Reference Facts

```yaml
- fact_id: f1
  subject: uart0_set_input:callback assignment
  relation: GUARDED_BY
  object: local IRQ-disable/restore interval
  certainty: derived
  conditions: []
  negated: true
- fact_id: f2
  subject: uart0_rx_interrupt:callback invocation
  relation: GUARDED_BY
  object: callback NULL test
  certainty: derived
  conditions: []
  negated: false
```
