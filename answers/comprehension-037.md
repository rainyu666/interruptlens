# comprehension-037

dpu_write waits on data->sem and dpu_isr gives the same semaphore conditionally. active_fb and next_idx are updated by dpu_write; the supplied ISR does not access them. Treat semaphore take/give as API-level operations, not direct application-level READS/WRITES of its internals.

Evidence: `drivers/display/display_socionext_dpu.c`, lines 124–136; `drivers/display/display_socionext_dpu.c`, lines 197–207; `drivers/display/display_socionext_dpu.c`, lines 39–56.

## Reference Facts

```yaml
- fact_id: f1
  subject: dpu_write
  relation: WAITS_FOR
  object: data->sem
  certainty: observed
  conditions: []
  negated: false
- fact_id: f2
  subject: dpu_isr
  relation: SIGNALS
  object: data->sem
  certainty: observed
  conditions:
  - shadow-load status bit
  negated: false
- fact_id: f3
  subject: dpu_isr
  relation: WRITES
  object: data->active_fb
  certainty: derived
  conditions: []
  negated: true
- fact_id: f4
  subject: dpu_isr
  relation: WRITES
  object: data->next_idx
  certainty: derived
  conditions: []
  negated: true
```
