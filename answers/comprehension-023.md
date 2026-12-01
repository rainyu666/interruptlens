# comprehension-023

No IRQ-disable call surrounds the publication in dcd_edpt_xfer. dcd_int_disable calls the platform NVIC_DisableIRQ(USBHS_IRQn), and dcd_int_enable reverses it. Thus exclusion depends on callers and current IRQ state; the local absence of masking does not prove an interrupt or race occurs.

Missing information: Caller IRQ-mask state, pending events and selected QingKe interrupt configuration.

Evidence: `src/portable/wch/dcd_ch32_usbhs.c`, lines 186–194; `src/portable/wch/dcd_ch32_usbhs.c`, lines 346–372.

## Reference Facts

```yaml
- fact_id: f1
  subject: dcd_int_disable
  relation: DISABLES
  object: USBHS_IRQn
  certainty: observed
  conditions: []
  negated: false
- fact_id: f2
  subject: dcd_int_enable
  relation: ENABLES
  object: USBHS_IRQn
  certainty: observed
  conditions: []
  negated: false
- fact_id: f3
  subject: dcd_edpt_xfer:descriptor stores
  relation: GUARDED_BY
  object: local IRQ-disable interval
  certainty: derived
  conditions: []
  negated: true
- fact_id: f4
  subject: USBHS_IRQHandler
  relation: PREEMPTS
  object: dcd_edpt_xfer
  certainty: unknown
  conditions: []
  negated: false
```
