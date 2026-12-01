# comprehension-007

process_poll sets the process needspoll flag and global poll_requested for a running/called process. do_poll tests and clears needspoll before delivering a poll event. accm_set_irq writes int1_mask/int2_mask; poll_handler reads them in normal process context. The supplied port1_isr does not directly access those masks.

Evidence: `os/sys/process.c`, lines 365–373; `os/sys/process.c`, lines 238–247; `arch/platform/z1/dev/adxl345.c`, lines 267–283; `arch/platform/z1/dev/adxl345.c`, lines 291–309; `arch/platform/z1/dev/adxl345.c`, lines 329–358.

## Reference Facts

```yaml
- fact_id: f1
  subject: process_poll
  relation: WRITES
  object: p->needspoll
  certainty: observed
  conditions:
  - p nonnull and running/called
  negated: false
- fact_id: f2
  subject: do_poll
  relation: READS
  object: p->needspoll
  certainty: observed
  conditions: []
  negated: false
- fact_id: f3
  subject: do_poll
  relation: WRITES
  object: p->needspoll=false
  certainty: observed
  conditions: []
  negated: false
- fact_id: f4
  subject: accm_set_irq
  relation: WRITES
  object: int1_mask
  certainty: observed
  conditions: []
  negated: false
- fact_id: f5
  subject: poll_handler
  relation: READS
  object: int1_mask
  certainty: observed
  conditions: []
  negated: false
- fact_id: f6
  subject: port1_isr
  relation: READS
  object: int1_mask or int2_mask
  certainty: derived
  conditions: []
  negated: true
```
