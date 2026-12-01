# comprehension-006

ISR(PORT1,port1_isr) expands through the selected macro to an interrupt(PORT1_VECTOR) declaration. The accelerometer branch calls process_poll; normal process polling later invokes poll_handler. The shared vector also has a CC2420 branch, so it is not an accelerometer-only handler.

Evidence: `arch/cpu/msp430/isr_compat.h`, lines 61–65; `arch/platform/z1/dev/adxl345.c`, lines 329–357; `arch/platform/z1/dev/adxl345.c`, lines 311–321; `os/sys/process.h`, lines 234–244.

## Reference Facts

```yaml
- fact_id: f1
  subject: port1_isr
  relation: REGISTERED_AS
  object: PORT1_VECTOR
  certainty: derived
  conditions:
  - selected GCC ISR macro branch
  negated: false
- fact_id: f2
  subject: port1_isr
  relation: CALLS
  object: process_poll
  certainty: observed
  conditions:
  - accelerometer flag, no CC2420 FIFOP flag, suppression timer expired
  negated: false
- fact_id: f3
  subject: accmeter_process
  relation: CALLS
  object: poll_handler
  certainty: observed
  conditions:
  - PROCESS_EVENT_POLL
  negated: false
- fact_id: f4
  subject: port1_isr
  relation: CALLS
  object: accm_int1_cb or accm_int2_cb directly
  certainty: derived
  conditions: []
  negated: true
```
