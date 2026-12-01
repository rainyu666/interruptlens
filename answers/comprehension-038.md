# comprehension-038

The write path requests a shadow load and waits on sem without a local irq-disable call. The configured IRQ is enabled and its source is unmasked in initialization. A blocked caller is not executing, so ISR execution during the wait is not itself proof of preemption of that caller. Exact runtime entry/nesting remains unknown.

Missing information: Runtime pending/mask state, resolved priority and whether the caller is executing or blocked.

Evidence: `drivers/display/display_socionext_dpu.c`, lines 118–136; `drivers/display/display_socionext_dpu.c`, lines 347–353; `drivers/display/display_socionext_dpu.c`, lines 299–302.

## Reference Facts

```yaml
- fact_id: f1
  subject: dpu_write:completion wait
  relation: GUARDED_BY
  object: local IRQ-disable interval
  certainty: derived
  conditions: []
  negated: true
- fact_id: f2
  subject: dpu_config_func_##id
  relation: ENABLES
  object: DT_INST_IRQN(id)
  certainty: observed
  conditions: []
  negated: false
- fact_id: f3
  subject: dpu_isr
  relation: PREEMPTS
  object: executing dpu_write
  certainty: unknown
  conditions: []
  negated: false
```
