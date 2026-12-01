# comprehension-039

Framebuffer selection and next_idx update occur before the completion wait. The shadow-load request also precedes that wait; the ISR gives sem only for its status bit. This establishes completion handoff in the source, not a semaphore critical section around those updates or proof that concurrent write callers are serialized.

Evidence: `drivers/display/display_socionext_dpu.c`, lines 82–115; `drivers/display/display_socionext_dpu.c`, lines 124–136; `drivers/display/display_socionext_dpu.c`, lines 197–207.

## Reference Facts

```yaml
- fact_id: f1
  subject: dpu_write:framebuffer and next_idx updates
  relation: GUARDED_BY
  object: data->sem critical section
  certainty: derived
  conditions: []
  negated: true
- fact_id: f2
  subject: dpu_write
  relation: CALLS
  object: dpu_trigger_content_stream_shadowload
  certainty: observed
  conditions: []
  negated: false
- fact_id: f3
  subject: dpu_write
  relation: WAITS_FOR
  object: data->sem
  certainty: observed
  conditions: []
  negated: false
- fact_id: f4
  subject: dpu_isr
  relation: SIGNALS
  object: data->sem
  certainty: observed
  conditions:
  - shadow-load status bit
  negated: false
```
