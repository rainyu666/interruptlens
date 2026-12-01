# comprehension-040

dpu_write programs the framebuffer address and requests pipeline shadow load, then waits on sem. On IRQ entry the handler reads and clears pending status; the shadow-load bit causes k_sem_give. A successful wait lets dpu_write return 0. The supplied source does not prove every physical frame has finished transmission, or that a particular signal belongs uniquely to this write.

Missing information: Hardware completion semantics and per-submission event association.

Evidence: `drivers/display/display_socionext_dpu.c`, lines 59–64; `drivers/display/display_socionext_dpu.c`, lines 124–136; `drivers/display/display_socionext_dpu.c`, lines 197–207.

## Reference Facts

```yaml
- fact_id: f1
  subject: dpu_write
  relation: CALLS
  object: dpu_trigger_content_stream_shadowload
  certainty: observed
  conditions: []
  negated: false
- fact_id: f2
  subject: dpu_trigger_content_stream_shadowload
  relation: CALLS
  object: DPU_TriggerPipelineShadowLoad
  certainty: observed
  conditions: []
  negated: false
- fact_id: f3
  subject: dpu_isr
  relation: SIGNALS
  object: data->sem
  certainty: observed
  conditions:
  - shadow-load status bit
  negated: false
- fact_id: f4
  subject: dpu_write
  relation: RETURNS
  object: '0'
  certainty: observed
  conditions:
  - completion wait returns
  negated: false
```
