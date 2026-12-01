# comprehension-036

DPU_DEVICE_INIT generates a config function using IRQ_CONNECT(...,dpu_isr,...), then irq_enable. dpu_isr reads and clears pending flags and only gives sem when the ExtDst0 shadow-load bit is set.

Evidence: `drivers/display/display_socionext_dpu.c`, lines 347–353; `drivers/display/display_socionext_dpu.c`, lines 197–207.

## Reference Facts

```yaml
- fact_id: f1
  subject: dpu_isr
  relation: REGISTERED_AS
  object: DT_INST_IRQN(id)
  certainty: observed
  conditions: []
  negated: false
- fact_id: f2
  subject: dpu_config_func_##id
  relation: ENABLES
  object: DT_INST_IRQN(id)
  certainty: observed
  conditions: []
  negated: false
- fact_id: f3
  subject: dpu_isr
  relation: SIGNALS
  object: data->sem
  certainty: observed
  conditions:
  - status & kDPU_Group0ExtDst0ShadowLoadInterrupt
  negated: false
```
