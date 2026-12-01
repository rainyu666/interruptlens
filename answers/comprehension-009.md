# comprehension-009

The pair is local to port setup in accm_init and has ended before later calls. accm_set_irq writes both masks without a local interrupt guard, and poll_handler consumes them in normal process context rather than directly inside port1_isr. This does not establish an ISR race on those masks.

Evidence: `arch/platform/z1/dev/adxl345.c`, lines 245–253; `arch/platform/z1/dev/adxl345.c`, lines 267–283; `arch/platform/z1/dev/adxl345.c`, lines 291–309; `arch/platform/z1/dev/adxl345.c`, lines 329–358.

## Reference Facts

```yaml
- fact_id: f1
  subject: accm_init:ADXL345_IE update
  relation: GUARDED_BY
  object: dint/eint interval
  certainty: derived
  conditions: []
  negated: false
- fact_id: f2
  subject: accm_set_irq:mask stores
  relation: GUARDED_BY
  object: accm_init dint/eint interval
  certainty: derived
  conditions: []
  negated: true
- fact_id: f3
  subject: poll_handler
  relation: READS
  object: int1_mask and int2_mask
  certainty: observed
  conditions: []
  negated: false
- fact_id: f4
  subject: port1_isr
  relation: READS
  object: int1_mask and int2_mask
  certainty: derived
  conditions: []
  negated: true
```
