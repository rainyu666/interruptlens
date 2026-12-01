# comprehension-010

With INT1 set, FIFOP clear and the suppression timer expired, port1_isr clears the pin flag and requests accmeter_process polling. process_poll marks pending work; process_run/do_poll later deliver PROCESS_EVENT_POLL, causing poll_handler to read ADXL345_INT_SOURCE. A matching INT1 mask and nonnull callback invoke accm_int1_cb. The INT2 test is an else-if, so an INT1 mask match suppresses that branch even when INT1 callback is NULL.

Evidence: `arch/platform/z1/dev/adxl345.c`, lines 334–340; `os/sys/process.c`, lines 365–373; `os/sys/process.c`, lines 238–247; `os/sys/process.c`, lines 304–310; `arch/platform/z1/dev/adxl345.c`, lines 313–321; `os/sys/process.h`, lines 244–244; `arch/platform/z1/dev/adxl345.c`, lines 291–309.

## Reference Facts

```yaml
- fact_id: f1
  subject: port1_isr
  relation: CALLS
  object: process_poll
  certainty: observed
  conditions:
  - INT1 flag && !FIFOP && timer_expired
  negated: false
- fact_id: f2
  subject: process_poll
  relation: WRITES
  object: p->needspoll
  certainty: observed
  conditions: []
  negated: false
- fact_id: f3
  subject: do_poll
  relation: CALLS
  object: call_process(PROCESS_EVENT_POLL)
  certainty: observed
  conditions:
  - p->needspoll
  negated: false
- fact_id: f4
  subject: accmeter_process
  relation: CALLS
  object: poll_handler
  certainty: observed
  conditions:
  - PROCESS_EVENT_POLL
  negated: false
- fact_id: f5
  subject: poll_handler
  relation: CALLS
  object: accm_int1_cb
  certainty: observed
  conditions:
  - ireg & int1_mask and callback nonnull
  negated: false
- fact_id: f6
  subject: poll_handler
  relation: CALLS
  object: accm_int2_cb
  certainty: observed
  conditions:
  - no INT1 mask match, INT2 mask match and callback nonnull
  negated: false
```
